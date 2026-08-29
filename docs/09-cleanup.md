# 09. クリーンアップ

## 目次
- [9.1 目的](#91-目的)
- [9.2 この手順で作成するもの（削除対象リソース）](#92-この手順で作成するもの削除対象リソース)
- [9.3 実施手順](#93-実施手順)
  - [9.3.1 VMを停止・定義解除する](#931-vmを停止定義解除する)
  - [9.3.2 ストレージプール・ディスク・イメージ・バックアップを削除する](#932-ストレージプールディスクイメージバックアップを削除する)
  - [9.3.3 KVM設定・鍵・インストールISOを削除する](#933-kvm設定鍵インストールisoを削除する)
  - [9.3.4 作業ディレクトリと env.sh を削除する](#934-作業ディレクトリと-envsh-を削除する)
  - [9.3.5 削除結果を確認する](#935-削除結果を確認する)
- [9.4 完了条件](#94-完了条件)

---

## 9.1 目的

検証完了後、または最初から再検証を行う場合に、本PoCで作成したすべてのVM（`gold-base`, `nginx01`, `image-scan`）、QCOW2ディスク、シードISO、ストレージプール、SSH鍵、作業ディレクトリ（`/data/almalinux9-golden-poc`）を完全に削除し、ホスト環境を検証開始前のクリーンな状態へ原状復帰します。

> [!CAUTION]
> **データディスクの内容も失われます。** 検証を完了した後、または最初からやり直す場合に限って実行してください。共有リソースである `default` ネットワークと `default` プールは削除しません。

---

## 9.2 この手順で作成するもの（削除対象リソース）

- 環境のクリーンアップ

---

## 9.3 実施手順

### 9.3.1 VMを停止・定義解除する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
(
source /data/almalinux9-golden-poc/env.sh
set -uo pipefail
FAILED=0

# KVMホストに登録されたVMのSSHホスト鍵を、実行ユーザーとrootの
# active known_hostsから削除する。ssh-keygen -Rはハッシュ化済みの
# known_hostsエントリにも対応する。
remove_known_host() {
  local HOST="$1"
  [ -n "${HOST}" ] || return 0
  if [ -f "${HOME}/.ssh/known_hosts" ]; then
    ssh-keygen -f "${HOME}/.ssh/known_hosts" -R "${HOST}" >/dev/null 2>&1 || true
  fi
  if sudo test -f /root/.ssh/known_hosts; then
    sudo ssh-keygen -f /root/.ssh/known_hosts -R "${HOST}" >/dev/null 2>&1 || true
  fi
}

# VM名は定義削除済みでも消せる。IPアドレスは現在のドメイン情報と
# defaultネットワークのDHCPリースの両方から取得して消す。
for VM in "${APP_VM}" "${GOLD_VM}" "${SCAN_VM}"; do
  case "${VM}" in
    "${APP_VM}") VM_MAC="${APP_VM_MAC}" ;;
    "${GOLD_VM}") VM_MAC="${GOLD_VM_MAC}" ;;
    "${SCAN_VM}") VM_MAC="${SCAN_VM_MAC}" ;;
  esac

  remove_known_host "${VM}"

  VM_IPS="$(sudo virsh domifaddr "${VM}" --source lease 2>/dev/null \
    | awk '$3=="ipv4" {sub(/\/.*/,"",$4); print $4}')"
  LEASE_IPS="$(sudo virsh net-dhcp-leases "${NET}" 2>/dev/null \
    | awk -v mac="${VM_MAC}" '
        tolower($0) ~ tolower(mac) {
          for (i = 1; i <= NF; i++) {
            if ($i ~ /^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+\//) {
              sub(/\/.*/, "", $i); print $i
            }
          }
        }
      ' | sort -u)"
  for VM_IP in ${VM_IPS} ${LEASE_IPS}; do
    remove_known_host "${VM_IP}"
  done
done

for VM in "${APP_VM}" "${GOLD_VM}" "${SCAN_VM}"; do
  if ! sudo virsh dominfo "${VM}" >/dev/null 2>&1; then
    printf 'VMは存在しません: %s\n' "${VM}"
    continue
  fi

  # 起動中・paused・managed save のいずれでも停止状態へ移行する
  STATE="$(sudo virsh domstate "${VM}" 2>/dev/null | tr -d '\r')"
  if [ "${STATE}" != 'shut off' ]; then
    sudo virsh destroy "${VM}" >/dev/null 2>&1 || true
  fi
  for _ in $(seq 1 20); do
    STATE="$(sudo virsh domstate "${VM}" 2>/dev/null | tr -d '\r' || true)"
    [ "${STATE}" = 'shut off' ] && break
    sleep 1
  done
  if [ "${STATE}" != 'shut off' ]; then
    echo "削除失敗: ${VM} を停止できません（状態: ${STATE:-不明}）" >&2
    FAILED=1
    continue
  fi

  sudo virsh managedsave-remove "${VM}" >/dev/null 2>&1 || true

  # libvirt / virsh の対応オプション差異を考慮して段階的に定義解除する
  if ! sudo virsh undefine "${VM}" --managed-save --snapshots-metadata \
      --checkpoints-metadata --nvram >/dev/null 2>&1 \
    && ! sudo virsh undefine "${VM}" --snapshots-metadata \
      --checkpoints-metadata --nvram >/dev/null 2>&1 \
    && ! sudo virsh undefine "${VM}" --nvram >/dev/null 2>&1 \
    && ! sudo virsh undefine "${VM}" >/dev/null 2>&1; then
    echo "削除失敗: ${VM} の定義を解除できません" >&2
    sudo virsh dominfo "${VM}" >&2 || true
    FAILED=1
    continue
  fi

  if sudo virsh dominfo "${VM}" >/dev/null 2>&1; then
    echo "削除失敗: ${VM} がまだ定義されています" >&2
    FAILED=1
  else
    printf 'VMを削除しました: %s\n' "${VM}"
  fi
done

[ "${FAILED}" -eq 0 ] || exit 1
)
```

### 9.3.2 ストレージプール・ディスク・イメージ・バックアップを削除する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
(
source /data/almalinux9-golden-poc/env.sh
set -euo pipefail

# 削除対象プールを抽出する（${POOL} + ターゲットが ${LAB_ROOT} 配下のプール）
TARGET_POOLS="$(
  for P in $(sudo virsh pool-list --all --name); do
    if [ -z "${P}" ]; then continue; fi
    if [ "${P}" = 'default' ]; then continue; fi
    if [ "${P}" = "${POOL}" ]; then printf '%s\n' "${P}"; continue; fi
    TGT="$(sudo virsh pool-dumpxml "${P}" 2>/dev/null \
      | sed -n 's:.*<path>\(.*\)</path>.*:\1:p' | head -1)"
    case "${TGT}" in
      "${LAB_ROOT}"|"${LAB_ROOT}"/*) printf '%s\n' "${P}" ;;
    esac
  done
)"

printf '削除対象プール:\n%s\n' "${TARGET_POOLS:-（なし）}"

for P in ${TARGET_POOLS}; do
  sudo virsh pool-destroy "${P}" >/dev/null 2>&1 || true
  sudo virsh pool-undefine "${P}" || true
done

sudo virsh pool-list --all

sudo rm -rf -- \
  "${LAB_ROOT}/disk" \
  "${LAB_ROOT}/image" \
  "${LAB_ROOT}/backup"
)
```

### 9.3.3 KVM設定・鍵・インストールISOを削除する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
(
source /data/almalinux9-golden-poc/env.sh
set -euo pipefail

sudo semanage fcontext -d "${SEED_DIR}(/.*)?" 2>/dev/null || true
sudo rm -rf -- \
  "${LAB_ROOT}/seed" \
  "${LAB_ROOT}/keys" \
  "${LAB_ROOT}/ks" \
  "${LAB_ROOT}/iso"
)
```

### 9.3.4 作業ディレクトリと `env.sh` を削除する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
sudo rm -rf -- "${LAB_ROOT}"
```

### 9.3.5 削除結果を確認する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
LAB_ROOT=/data/almalinux9-golden-poc
POOL=almalinux9_golden_pool
APP_VM=nginx01
GOLD_VM=gold-base
SCAN_VM=image-scan

for VM in "${APP_VM}" "${GOLD_VM}" "${SCAN_VM}"; do
  if sudo virsh dominfo "${VM}" >/dev/null 2>&1; then
    echo "削除失敗: ${VM}" >&2
    exit 1
  fi
done

REMAINING_POOLS="$(
  for P in $(sudo virsh pool-list --all --name); do
    if [ -z "${P}" ]; then continue; fi
    if [ "${P}" = 'default' ]; then continue; fi
    if [ "${P}" = "${POOL}" ]; then printf '%s\n' "${P}"; continue; fi
    TGT="$(sudo virsh pool-dumpxml "${P}" 2>/dev/null \
      | sed -n 's:.*<path>\(.*\)</path>.*:\1:p' | head -1)"
    case "${TGT}" in
      "${LAB_ROOT}"|"${LAB_ROOT}"/*) printf '%s\n' "${P}" ;;
    esac
  done
)"

if [ -n "${REMAINING_POOLS}" ]; then
  printf 'プール削除失敗:\n%s\n' "${REMAINING_POOLS}" >&2
  exit 1
fi

if [ -e "${LAB_ROOT}" ]; then
  echo "ディレクトリ削除失敗: ${LAB_ROOT}" >&2
  exit 1
fi

sudo virsh list --all
sudo virsh pool-list --all
echo '既存環境の削除が完了しました。default プールと default ネットワークのみが残ります。'
```

---

## 9.4 完了条件

1. `gold-base`, `nginx01`, `image-scan` のVM定義がすべて削除されていること（`virsh list --all` で表示されないこと）。
2. `almalinux9_golden_pool` および関連プールがすべて削除されていること（`default` プールのみ残存）。
3. 作業ディレクトリ `/data/almalinux9-golden-poc` が存在しないこと。
4. KVMホストの `known_hosts` から対象VMのエントリが削除されていること。
