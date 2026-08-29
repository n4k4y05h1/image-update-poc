# 05. v1 ゴールデンイメージの作成と検証

## 目次
- [5.1 目的](#51-目的)
- [5.2 この手順で作成するもの](#52-この手順で作成するもの)
- [5.3 実施手順](#53-実施手順)
  - [5.3.1 ゴールデンイメージを作成する](#531-ゴールデンイメージを作成する)
  - [5.3.2 イメージの署名と検証を行う](#532-イメージの署名と検証を行う)
  - [5.3.3 検証結果を確認する](#533-検証結果を確認する)
- [5.4 完了条件](#54-完了条件)

---

## 5.1 目的

メンテナンスVM `gold-base` のOSディスクを作業用コピーへ複製し、`virt-sysprep` による一般化（個体情報・SSHホスト鍵・machine-id等の除去）およびスパース化を行って、配布用ゴールデンイメージ `almalinux9-gold-v1.qcow2` を作成・検証します。

---

## 5.2 この手順で作成するもの

- ゴールデンイメージ作成
- マニフェスト・署名・検査レポート

---

## 5.3 実施手順

### 5.3.1 ゴールデンイメージを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

KVMホストで、停止済みの `gold-base` のディスクを**別ファイルへ複製してから** `virt-sysprep` を実行します。メンテナンスVM自身のディスクには `virt-sysprep` を直接実行しません。これにより、`gold-base` は次回の更新元としてそのまま維持されます。

```bash
source /data/almalinux9-golden-poc/env.sh
export GOLD_V1_WORK=${LAB_ROOT}/image/almalinux9-gold-v1-work.qcow2
sudo virsh domstate ${GOLD_VM}   # shut off を確認

# まず稼働元ディスクを配布イメージ用の作業コピーへ複製する
sudo qemu-img convert -p -O qcow2 \
  "${LAB_ROOT}/disk/${OS_VOL_GOLD}" "${GOLD_V1_WORK}"

# 既定のsysprep処理を省略せず、個体情報・キャッシュ・履歴などを除去する
sudo virt-sysprep -a "${GOLD_V1_WORK}"

# machine-idを確実に空にし、未使用領域を圧縮する
sudo guestfish --rw -a "${GOLD_V1_WORK}" -i truncate /etc/machine-id
sudo virt-sparsify --in-place "${GOLD_V1_WORK}"

sudo mv "${GOLD_V1_WORK}" "${GOLD_IMAGE_V1}"

# 配布前検証
sudo virt-cat -a "${GOLD_IMAGE_V1}" /etc/machine-id | wc -c
sudo virt-ls -a "${GOLD_IMAGE_V1}" /etc/ssh | grep ssh_host \
  && { echo 'ERROR: SSHホスト鍵が残っています' >&2; exit 1; } \
  || echo 'OK: SSH host keys removed'
sudo qemu-img info "${GOLD_IMAGE_V1}"
sha256sum "${GOLD_IMAGE_V1}" | tee "${GOLD_IMAGE_V1}.sha256"
```

### 5.3.2 イメージの署名と検証を行う

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

[03. スキャン・署名環境の準備](03-scan-and-sign-setup.md) を実施済みなら、ここでv1イメージを検査・署名します。

```bash
source /data/almalinux9-golden-poc/env.sh
if [ -x "${LAB_ROOT}/bin/scan-image.sh" ]; then
  "${LAB_ROOT}/bin/scan-image.sh" "${GOLD_IMAGE_V1}"
else
  echo 'SKIP: 署名・脆弱性検査は未導入です（[03. スキャン・署名環境の準備](03-scan-and-sign-setup.md) 参照）'
fi
```

### 5.3.3 検証結果を確認する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

`ATTEST_ENABLE=on` で実行した場合は、KVMホストでv1イメージの署名・ハッシュ・検査結果を確認します。

```bash
source /data/almalinux9-golden-poc/env.sh
BASE_V1="$(basename "${GOLD_IMAGE_V1}" .qcow2)"

ls -lh \
  "${SCAN_REPORT_DIR}/${BASE_V1}-attest.log" \
  "${SCAN_REPORT_DIR}/${BASE_V1}-verify.log" \
  "${SCAN_REPORT_DIR}/${BASE_V1}.manifest" \
  "${SCAN_REPORT_DIR}/${BASE_V1}.manifest.asc" \
  "${SCAN_REPORT_DIR}/${BASE_V1}-trivy.json" \
  "${GOLD_IMAGE_V1}.manifest" \
  "${GOLD_IMAGE_V1}.manifest.asc"

grep -E '^(image|sha256|scan_result|trivy_os_support|trivy_version|scan_date)=' \
  "${GOLD_IMAGE_V1}.manifest"
grep -F 'VERIFY_RESULT=pass' \
  "${SCAN_REPORT_DIR}/${BASE_V1}-verify.log"

test "$(sed -n 's/^image=//p' "${GOLD_IMAGE_V1}.manifest")" = \
  "$(basename "${GOLD_IMAGE_V1}")"
test "$(sed -n 's/^sha256=//p' "${GOLD_IMAGE_V1}.manifest")" = \
  "$(sha256sum "${GOLD_IMAGE_V1}" | cut -d' ' -f1)"
test -s "${SCAN_REPORT_DIR}/${BASE_V1}-trivy.json"
```

---

## 5.4 完了条件

1. `${GOLD_IMAGE_V1}`（`almalinux9-gold-v1.qcow2`）が作成されていること。
2. 配布イメージ内の `/etc/machine-id` が空（0バイト）であり、SSHホスト鍵が除去されていること（`OK: SSH host keys removed`）。
3. SHA-256ハッシュファイルが生成されていること。
4. スキャンを実施した場合は、`VERIFY_RESULT=pass` が確認でき、署名・マニフェスト・検査レポートが生成されていること。
