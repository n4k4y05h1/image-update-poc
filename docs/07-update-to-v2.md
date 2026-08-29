# 07. v2イメージ作成とOSディスク差し替え

## 目次
- [7.1 目的](#71-目的)
- [7.2 この手順で作成するもの](#72-この手順で作成するもの)
- [7.3 実施手順](#73-実施手順)
  - [7.3.1 gold-base を起動・更新する](#731-gold-base-を起動更新する)
  - [7.3.2 v2ゴールデンイメージを作成する](#732-v2ゴールデンイメージを作成する)
  - [7.3.3 イメージの署名と検証を行う](#733-イメージの署名と検証を行う)
  - [7.3.4 nginx01 のOSディスク（vda）をv2へ差し替える](#734-nginx01-のosディスクvdaをv2へ差し替える)
  - [7.3.5 更新後の動作を検証する](#735-更新後の動作を検証する)
- [7.4 完了条件](#74-完了条件)

---

## 7.1 目的

メンテナンスVM `gold-base` のOSパッケージ更新（`dnf update`）および新規パッケージ（`jq`）の追加を行い、v2ゴールデンイメージを作成します。その後、稼働中の業務VM `nginx01` を停止し、永続データ（`vdb`）を保持したままOSディスク（`vda`）のみをv2イメージへ差し替えて起動し、サービスおよびデータの継続性を検証します。

---

## 7.2 この手順で作成するもの

- v2ゴールデンイメージ作成

---

## 7.3 実施手順

### 7.3.1 `gold-base` を起動・更新する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

KVMホストで `gold-base` を起動しSSH接続します。

```bash
source /data/almalinux9-golden-poc/env.sh
sudo virsh start ${GOLD_VM}
GOLD_IP="$(sudo virsh domifaddr ${GOLD_VM} --source lease | awk '$3=="ipv4" {sub(/\/.*/,"",$4);print $4;exit}')"
printf 'GOLD_IP=%s\n' "${GOLD_IP}"

# gold-baseは前回起動時にcloud-initの状態をリセットしているため、
# 起動のたびにSSHホスト鍵が再生成される。接続前に古いホスト鍵を削除する。
ssh-keygen -R "${GOLD_IP}" >/dev/null 2>&1 || true

ssh -o StrictHostKeyChecking=accept-new \
  -i "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519" \
  "${ADMIN_USER}@${GOLD_IP}"
```

**`gold-base` 内** で更新とクリーンアップを実行します。

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-%E3%83%A1%E3%83%B3%E3%83%86%E3%83%8A%E3%83%B3%E3%82%B9VM-yellow?style=for-the-badge)


```bash
# v1からのアップデート
sudo dnf -y update
sudo dnf -y install jq
jq --version
sudo sed -i 's/version=v1/version=v2/' /etc/golden-image-release
printf 'update=dnf-update+jq\n' | sudo tee -a /etc/golden-image-release
cat /etc/golden-image-release

# クリーンアップ
sudo dnf -y remove --oldinstallonly --setopt installonly_limit=2 kernel || true
sudo dnf clean all
sudo rm -rf /var/cache/dnf/*
sudo find /var/log -type f -name '*.log' -exec truncate -s 0 {} +
sudo truncate -s 0 /var/log/wtmp /var/log/btmp /var/log/lastlog
sudo journalctl --rotate
sudo journalctl --vacuum-time=1s
sudo rm -rf /var/log/anaconda /tmp/* /var/tmp/*
sudo rm -f /root/anaconda-ks.cfg /root/original-ks.cfg /root/ks-post.log
sudo cloud-init clean --logs --seed
sudo rm -rf /var/lib/cloud/*
rm -f ~/.ssh/known_hosts
sudo rm -f /root/.ssh/known_hosts
cat /dev/null > ~/.bash_history
sudo sh -c 'cat /dev/null > /root/.bash_history'
history -c
unset HISTFILE
sudo fstrim -av
sudo poweroff
```

### 7.3.2 v2ゴールデンイメージを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
export GOLD_V2_WORK=${LAB_ROOT}/image/almalinux9-gold-v2-work.qcow2
sudo virsh domstate ${GOLD_VM}   # shut off を確認
sudo qemu-img convert -p -O qcow2 \
  "${LAB_ROOT}/disk/${OS_VOL_GOLD}" "${GOLD_V2_WORK}"
sudo virt-sysprep -a "${GOLD_V2_WORK}"
sudo guestfish --rw -a "${GOLD_V2_WORK}" -i truncate /etc/machine-id
sudo virt-sparsify --in-place "${GOLD_V2_WORK}"
sudo mv "${GOLD_V2_WORK}" "${GOLD_IMAGE_V2}"

sudo virt-cat -a "${GOLD_IMAGE_V2}" /etc/machine-id | wc -c
sudo virt-ls -a "${GOLD_IMAGE_V2}" /etc/ssh | grep ssh_host \
  && { echo 'ERROR: SSHホスト鍵が残っています' >&2; exit 1; } \
  || echo 'OK: SSH host keys removed'
sha256sum "${GOLD_IMAGE_V2}" | tee "${GOLD_IMAGE_V2}.sha256"
sudo qemu-img info "${GOLD_IMAGE_V2}"
```

### 7.3.3 イメージの署名と検証を行う

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

#### 7.3.3.1 検証

```bash
source /data/almalinux9-golden-poc/env.sh
if [ -x "${LAB_ROOT}/bin/scan-image.sh" ]; then
  "${LAB_ROOT}/bin/scan-image.sh" "${GOLD_IMAGE_V2}"
else
  echo 'SKIP: 署名・脆弱性検査は未導入です（[03. スキャン・署名環境の準備](03-scan-and-sign-setup.md) 参照）'
fi
```

#### 7.3.3.2 検証結果の確認

```bash
source /data/almalinux9-golden-poc/env.sh
BASE_V1="$(basename "${GOLD_IMAGE_V1}" .qcow2)"
BASE_V2="$(basename "${GOLD_IMAGE_V2}" .qcow2)"

ls -lh \
  "${SCAN_REPORT_DIR}/${BASE_V2}-attest.log" \
  "${SCAN_REPORT_DIR}/${BASE_V2}-verify.log" \
  "${SCAN_REPORT_DIR}/${BASE_V2}.manifest" \
  "${SCAN_REPORT_DIR}/${BASE_V2}.manifest.asc" \
  "${SCAN_REPORT_DIR}/${BASE_V2}-trivy.json" \
  "${GOLD_IMAGE_V2}.manifest" \
  "${GOLD_IMAGE_V2}.manifest.asc"

grep -E '^(image|sha256|scan_result|trivy_os_support|trivy_version|scan_date)=' \
  "${GOLD_IMAGE_V2}.manifest"
grep -F 'VERIFY_RESULT=pass' \
  "${SCAN_REPORT_DIR}/${BASE_V2}-verify.log"

test "$(sed -n 's/^image=//p' "${GOLD_IMAGE_V2}.manifest")" = \
  "$(basename "${GOLD_IMAGE_V2}")"
test "$(sed -n 's/^sha256=//p' "${GOLD_IMAGE_V2}.manifest")" = \
  "$(sha256sum "${GOLD_IMAGE_V2}" | cut -d' ' -f1)"
test -s "${SCAN_REPORT_DIR}/${BASE_V2}-trivy.json"

test "$(sed -n 's/^sha256=//p' "${GOLD_IMAGE_V1}.manifest")" != \
  "$(sed -n 's/^sha256=//p' "${GOLD_IMAGE_V2}.manifest")"
```

### 7.3.4 `nginx01` のOSディスク（vda）をv2へ差し替える

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

> [!WARNING]
> この手順は `nginx01` の **OSディスク（vda）だけ** を置き換えます。`nginx01-data.qcow2`（vdb）は絶対に削除・置換しないでください。

```bash
source /data/almalinux9-golden-poc/env.sh

# 1. 停止と接続確認
sudo virsh shutdown ${APP_VM}
while [ "$(sudo virsh domstate ${APP_VM})" != "shut off" ]; do sleep 3; done
sudo virsh domblklist ${APP_VM}

# 2. 7.3.3のscan-image.shで、署名・ハッシュ・検査結果の検証まで完了済み

# 3. v2 を事前展開し、既存OSはロールバック用に退避
sudo qemu-img convert -p -O qcow2 "${GOLD_IMAGE_V2}" "${APP_OS_PATH}.new"
sudo mv "${APP_OS_PATH}" "${APP_OS_PATH}.bak-v1-$(date +%Y%m%d-%H%M%S)"
sudo mv "${APP_OS_PATH}.new" "${APP_OS_PATH}"
sudo qemu-img info "${APP_OS_PATH}"

# 4. vdb が既存データディスクのままであることを再確認して起動
sudo virsh domblklist ${APP_VM}
sudo virsh start ${APP_VM}
```

### 7.3.5 更新後の動作を検証する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
APP_IP="$(sudo virsh domifaddr ${APP_VM} --source lease | awk '$3=="ipv4" {sub(/\/.*/,"",$4);print $4;exit}')"
printf 'APP_IP=%s\n' "${APP_IP}"

source /data/almalinux9-golden-poc/env.sh
APP_IP="$(sudo virsh domifaddr ${APP_VM} --source lease | awk '$3=="ipv4" {sub(/\/.*/,"",$4);print $4;exit}')"
curl -fsS "http://${APP_IP}/" | tee ${LAB_ROOT}/backup/curl-after-update.html
grep -F 'NGINX VM OS Update PoC' ${LAB_ROOT}/backup/curl-after-update.html
grep -F 'persistent-data=v1' ${LAB_ROOT}/backup/curl-after-update.html

# 新OS世代と追加パッケージの確認
ssh -o StrictHostKeyChecking=accept-new \
  -i "${LAB_ROOT}/keys/${ADMIN_USER}_ed25519" \
  "${ADMIN_USER}@${APP_IP}" \
  'cloud-init status --wait; hostnamectl --static; cat /etc/golden-image-release; rpm -q jq; findmnt -n -o SOURCE,FSTYPE /data; systemctl is-active nginx'
```

---

## 7.4 完了条件

1. `almalinux9-gold-v2.qcow2` が作成されていること。
2. `nginx01` の `vda` がv2イメージに差し替えられ、正常に起動すること。
3. `curl` により HTTP 200 で `NGINX VM OS Update PoC` および以前作成した永続データ `persistent-data=v1` が応答されること。
4. `/etc/golden-image-release` に `version=v2` が含まれ、`jq` コマンドが利用可能であること。
5. ホスト名 `nginx01`、SSHホスト鍵、`/data` のマウント、NGINXの稼働がすべて維持されていること。
