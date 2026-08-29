# 06. 業務VMの構築・初期設定・動作確認

## 目次
- [6.1 目的](#61-目的)
- [6.2 この手順で作成するもの](#62-この手順で作成するもの)
- [6.3 実施手順](#63-実施手順)
  - [6.3.1 nginx01用ディスクを準備する](#631-nginx01用ディスクを準備する)
  - [6.3.2 nginx01用NoCloudシードISOを作成する](#632-nginx01用nocloudシードisoを作成する)
  - [6.3.3 nginx01を構築して初期設定する](#633-nginx01を構築して初期設定する)
  - [6.3.4 初回のHTTP接続を確認する](#634-初回のhttp接続を確認する)
- [6.4 完了条件](#64-完了条件)

---

## 6.1 目的

v1ゴールデンイメージから業務VM `nginx01` のOSディスク（`vda`）を展開し、独立した永続データディスク（`vdb`）とVM固有設定（ホスト名・SSH鍵等）を保持するNoCloudシードISO（`sda`）を接続してVMを起動・初期化し、Webサービス（NGINX）の初期応答を確認します。

---

## 6.2 この手順で作成するもの

- 業務VM OSディスク作成
- 業務VM 永続データディスク作成
- NoCloudシードISO作成
- 業務VMの起動

---

## 6.3 実施手順

### 6.3.1 `nginx01` 用ディスクを準備する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)


#### 6.3.1.1 OSディスク作成

```bash
source /data/almalinux9-golden-poc/env.sh

sudo qemu-img convert -p -O qcow2 "${GOLD_IMAGE_V1}" "${APP_OS_PATH}"
```

#### 6.3.1.2 データディスク作成

```bash
source /data/almalinux9-golden-poc/env.sh
# 新規の永続データディスクを作成し、XFSとラベルを設定
sudo virsh vol-create-as --pool ${POOL} --name ${DATA_VOL_APP} \
  --capacity 20GiB --allocation 0 --format qcow2
sudo virt-format --format=qcow2 --filesystem=xfs --label=${DATA_LABEL} \
  -a "${APP_DATA_PATH}"
sudo virsh pool-refresh ${POOL}
sudo virt-filesystems --format=qcow2 --filesystems --long --uuid \
  -a "${APP_DATA_PATH}"
```

### 6.3.2 `nginx01` 用NoCloudシードISOを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
SEED_WORK=${SEED_DIR}/nginx01
mkdir -p "${SEED_WORK}"
chmod 700 "${SEED_WORK}"

# OSディスク差し替え後も同じサーバーとして識別できるよう、nginx01固有のSSHホスト鍵を作成する。
ssh-keygen -q -t ed25519 -N '' \
  -f "${SEED_WORK}/ssh_host_ed25519_key"

cat > "${SEED_WORK}/meta-data" <<'EOF'
instance-id: nginx01
local-hostname: nginx01
EOF

cat > "${SEED_WORK}/network-config" <<'EOF'
version: 2
ethernets:
  eth0:
    match:
      name: "en*"
    dhcp4: true
EOF

cat > "${SEED_WORK}/user-data" <<EOF
#cloud-config
hostname: nginx01
manage_etc_hosts: true
ssh_pwauth: false
disable_root: true
users:
  - name: ${ADMIN_USER}
    groups: [wheel]
    shell: /bin/bash
    lock_passwd: false
    ssh_authorized_keys:
      - $(cat "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519.pub")
ssh_keys:
  ed25519_private: |
$(sed 's/^/    /' "${SEED_WORK}/ssh_host_ed25519_key")
  ed25519_public: $(cat "${SEED_WORK}/ssh_host_ed25519_key.pub")
EOF

sudo xorriso -as mkisofs -volid cidata -joliet -rock \
  -output "${SEED_ISO_APP}" \
  "${SEED_WORK}/meta-data" "${SEED_WORK}/user-data" "${SEED_WORK}/network-config"
sudo semanage fcontext -a -t virt_content_t "${SEED_DIR}(/.*)?" 2>/dev/null || true
sudo restorecon -RFv "${SEED_DIR}"
ls -lh "${SEED_ISO_APP}"
```

### 6.3.3 `nginx01` を構築して初期設定する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
sudo virt-install \
  --name ${APP_VM} --memory 2048 --vcpus 2 \
  --os-variant almalinux9 --import \
  --disk path=${APP_OS_PATH},format=qcow2,bus=virtio,target.dev=vda \
  --disk path=${APP_DATA_PATH},format=qcow2,bus=virtio,target.dev=vdb \
  --disk path=${SEED_ISO_APP},device=cdrom,bus=sata,target.dev=sda,readonly=on \
  --network network=${NET},model=virtio,mac=${APP_VM_MAC} \
  --graphics vnc,listen=127.0.0.1,port=-1 --video virtio \
  --console pty,target_type=serial --noautoconsole
```

KVMホストから管理者SSH鍵で接続します。

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
APP_IP="$(sudo virsh domifaddr ${APP_VM} --source lease | awk '$3=="ipv4" {sub(/\/.*/,"",$4);print $4;exit}')"
ssh -o StrictHostKeyChecking=accept-new \
  -i "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519" \
  "${ADMIN_USER}@${APP_IP}"
```

以下は **`nginx01` 内** で実行します。

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-NGINX_VM-red?style=for-the-badge)


```bash
cloud-init status --wait
hostnamectl --static
findmnt -n -o SOURCE,FSTYPE /data
sudo mkdir -p /data/www/html
sudo restorecon -RF /data/www/html
cat <<'EOF' | sudo tee /data/www/html/index.html >/dev/null
<!doctype html>
<html lang="ja"><body><h1>NGINX VM OS Update PoC</h1><p>persistent-data=v1</p></body></html>
EOF
sudo restorecon -v /data/www/html/index.html
sudo systemctl enable --now nginx
sudo nginx -t
sudo systemctl is-active nginx
exit
```

### 6.3.4 初回のHTTP接続を確認する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
APP_IP="$(sudo virsh domifaddr ${APP_VM} --source lease | awk '$3=="ipv4" {sub(/\/.*/,"",$4);print $4;exit}')"

curl -fsS "http://${APP_IP}/" | tee ${LAB_ROOT}/backup/curl-before-update.html
grep -F 'NGINX VM OS Update PoC' ${LAB_ROOT}/backup/curl-before-update.html
grep -F 'persistent-data=v1' ${LAB_ROOT}/backup/curl-before-update.html
```

---

## 6.4 完了条件

1. `nginx01` が起動し、DHCPからIPアドレスが割り当てられていること。
2. ホスト名が `nginx01` に設定され、管理者用ED25519鍵でSSHログインできること。
3. `/data` がXFSファイルシステム（ラベル `nginx01-data`）としてマウントされていること。
4. `curl` により HTTP 200 で `NGINX VM OS Update PoC` および `persistent-data=v1` のレスポンスが得られること。
