# 04. メンテナンスVMの構築

## 目次
- [4.1 目的](#41-目的)
- [4.2 この手順で作成するもの](#42-この手順で作成するもの)
- [4.3 実施手順](#43-実施手順)
  - [4.3.1 管理者用SSH鍵とsudoパスワードのハッシュを作る](#431-管理者用ssh鍵とsudoパスワードのハッシュを作る)
  - [4.3.2 Kickstartを作成する](#432-kickstartを作成する)
  - [4.3.3 gold-base 用OSディスクを作成する](#433-gold-base-用osディスクを作成する)
  - [4.3.4 Kickstartで gold-base をインストールする](#434-kickstartで-gold-base-をインストールする)
  - [4.3.5 ゴールデンVMを検証し、イメージ化前にクリーンアップする](#435-ゴールデンvmを検証しイメージ化前にクリーンアップする)
- [4.4 完了条件](#44-完了条件)

---

## 4.1 目的

ゴールデンイメージのベースとなるメンテナンスVM `gold-base` を構築します。必要な共通パッケージ（cloud-init, nginx 等）やマウント設定をあらかじめ組み込み、停止前に不要なキャッシュ・一時ファイル・ログを除去してベースイメージ化の準備を整えます。

---

## 4.2 この手順で作成するもの

- メンテナンスVM構築

---

## 4.3 実施手順

### 4.3.1 管理者用SSH鍵とsudoパスワードのハッシュを作る

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

メンテナンスVMと業務VMへのSSHログイン用SSH鍵を作成します。

```bash
source /data/almalinux9-golden-poc/env.sh
mkdir -p "${LAB_ROOT}/keys"
chmod 700 "${LAB_ROOT}/keys"

if [ ! -f "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519" ]; then
  ssh-keygen -q -t ed25519 -N '' \
    -C "${ADMIN_USER}@kvm-admin" \
    -f "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519"
fi
chmod 600 "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519"
chmod 644 "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519.pub"
ADMIN_SSH_PUBLIC_KEY="$(cat "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519.pub")"
test -n "${ADMIN_SSH_PUBLIC_KEY}"

read -rsp "${ADMIN_USER} のsudo用初期パスワード: " ADMIN_PASSWORD; echo
ADMIN_PASSWORD_HASH="$(openssl passwd -6 "${ADMIN_PASSWORD}")"
unset ADMIN_PASSWORD
test -n "${ADMIN_PASSWORD_HASH}"
printf 'ADMIN_USER=%s\nSSH_PUBLIC_KEY=%s\n' \
  "${ADMIN_USER}" "${ADMIN_SSH_PUBLIC_KEY}"
```

### 4.3.2 Kickstartを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
test -n "${ADMIN_PASSWORD_HASH:-}"
test -n "${ADMIN_SSH_PUBLIC_KEY:-}"
cat > ${LAB_ROOT}/ks/gold-base.ks <<EOF
#version=RHEL9
text
eula --agreed
firstboot --disable
reboot
lang ja_JP.UTF-8
keyboard --vckeymap=jp --xlayouts='jp'
timezone Asia/Tokyo --utc
network --bootproto=dhcp --device=link --activate --hostname=gold-base
rootpw --lock
user --name=${ADMIN_USER} --groups=wheel --iscrypted --password=${ADMIN_PASSWORD_HASH}
sshkey --username=${ADMIN_USER} "${ADMIN_SSH_PUBLIC_KEY}"
firewall --enabled --service=ssh --service=http
selinux --enforcing
services --enabled="sshd,chronyd"
ignoredisk --only-use=vda
zerombr
clearpart --all --initlabel --drives=vda
part /boot --fstype=xfs --size=2048 --ondisk=vda
part / --fstype=xfs --grow --ondisk=vda
bootloader --location=mbr --boot-drive=vda --append="console=tty0 console=ttyS0,115200n8 crashkernel=no"
%addon com_redhat_kdump --disable
%end
%packages
@^minimal-environment
cloud-init
nginx
policycoreutils-python-utils
%end
%post --log=/root/ks-post.log
set -euxo pipefail
mkdir -p /etc/cloud/cloud.cfg.d /etc/nginx/conf.d /etc/ssh/sshd_config.d
cat > /etc/cloud/cloud.cfg.d/99-datasource.cfg <<'EOC'
datasource_list: [ NoCloud, None ]
EOC
cat > /etc/ssh/sshd_config.d/20-password-auth.conf <<'EOC'
PasswordAuthentication no
KbdInteractiveAuthentication no
UsePAM yes
EOC
cat > /etc/nginx/conf.d/10-golden.conf <<'EOC'
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    root /data/www/html;
    index index.html;
    location / { try_files \$uri \$uri/ =404; }
}
EOC
cat > /etc/systemd/system/data.mount <<'EOC'
[Unit]
Description=NGINX persistent data disk
Before=local-fs.target
[Mount]
What=/dev/disk/by-label/${DATA_LABEL}
Where=/data
Type=xfs
Options=defaults
[Install]
WantedBy=local-fs.target
EOC
mkdir -p /etc/systemd/system/nginx.service.d
cat > /etc/systemd/system/nginx.service.d/data.conf <<'EOC'
[Unit]
Requires=data.mount
After=data.mount
EOC
semanage fcontext -a -t httpd_sys_content_t '/data/www/html(/.*)?' || true
systemctl enable nginx data.mount
printf 'gold-base version=v1 built=%s\n' "\$(date -Is)" > /etc/golden-image-release
restorecon -RF /etc/nginx /etc/systemd/system /etc/golden-image-release
%end
EOF
sudo ksvalidator ${LAB_ROOT}/ks/gold-base.ks
unset ADMIN_PASSWORD_HASH ADMIN_SSH_PUBLIC_KEY
```

### 4.3.3 `gold-base` 用OSディスクを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
sudo virsh vol-create-as --pool ${POOL} --name ${OS_VOL_GOLD} \
  --capacity 40GiB --format qcow2
sudo virsh vol-info --pool ${POOL} ${OS_VOL_GOLD}
```

### 4.3.4 Kickstartで `gold-base` をインストールする

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
sudo virt-install \
  --name ${GOLD_VM} --memory 4096 --vcpus 2 \
  --os-variant almalinux9 \
  --disk vol=${POOL}/${OS_VOL_GOLD},target.dev=vda,bus=virtio \
  --network network=${NET},model=virtio,mac=${GOLD_VM_MAC} \
  --location ${INSTALL_ISO} \
  --graphics vnc,listen=127.0.0.1,port=-1 --video virtio \
  --console pty,target_type=serial \
  --initrd-inject=${LAB_ROOT}/ks/gold-base.ks \
  --extra-args "inst.ks=file:/gold-base.ks console=tty0 console=ttyS0,115200n8" \
  --autoconsole text --wait -1
```

インストール完了後、DHCPアドレスを取得してSSH接続します。

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
GOLD_IP="$(sudo virsh domifaddr ${GOLD_VM} --source lease | awk '$3=="ipv4" {sub(/\/.*/,"",$4);print $4;exit}')"
printf 'GOLD_IP=%s\n' "${GOLD_IP}"
ssh -o StrictHostKeyChecking=accept-new \
  -i "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519" \
  "${ADMIN_USER}@${GOLD_IP}"
```

### 4.3.5 ゴールデンVMを検証し、イメージ化前にクリーンアップする

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-%E3%83%A1%E3%83%B3%E3%83%86%E3%83%8A%E3%83%B3%E3%82%B9VM-yellow?style=for-the-badge)

```bash
# 1. 構成とサービスを検証する
sudo sshd -T | grep '^passwordauthentication no$'
test -s ~/.ssh/authorized_keys
sudo nginx -t
sudo systemctl is-enabled nginx data.mount
cat /etc/golden-image-release

# 2. OSを更新し、古いカーネルを整理する
sudo dnf -y update
sudo dnf -y remove --oldinstallonly --setopt installonly_limit=2 kernel || true

# 3. パッケージキャッシュを削除する
sudo dnf clean all
sudo rm -rf /var/cache/dnf/*

# 4. ログを空にする。ファイル自体は削除しない
sudo find /var/log -type f -name '*.log' -exec truncate -s 0 {} +
sudo truncate -s 0 /var/log/wtmp /var/log/btmp /var/log/lastlog
sudo journalctl --rotate
sudo journalctl --vacuum-time=1s
sudo rm -rf /var/log/anaconda

# 5. 一時ファイルとインストーラ生成物を削除する
sudo rm -rf /tmp/* /var/tmp/*
sudo rm -f /root/anaconda-ks.cfg /root/original-ks.cfg /root/ks-post.log

# 6. cloud-initの実行状態とキャッシュを削除する
sudo cloud-init clean --logs --seed
sudo rm -rf /var/lib/cloud/*

# 7. 接続履歴とシェル履歴を削除する
rm -f ~/.ssh/known_hosts
sudo rm -f /root/.ssh/known_hosts
cat /dev/null > ~/.bash_history
sudo sh -c 'cat /dev/null > /root/.bash_history'
history -c
unset HISTFILE

# 8. 未使用領域をdiscardして停止する
sudo fstrim -av
sudo poweroff
```

---

## 4.4 完了条件

1. `gold-base` のKickstartインストールが正常に完了すること。
2. KVMホストから管理者用ED25519鍵を用いてSSH接続でき、パスワード認証が無効化されていること。
3. `nginx` および `data.mount` が自動起動（`enabled`）設定されていること。
4. クリーンアップ後に `gold-base` が正常に `shut off` 状態となっていること。
