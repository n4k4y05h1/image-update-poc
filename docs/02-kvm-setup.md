# 02. KVMホストのセットアップ

## 目次
- [2.1 目的](#21-目的)
- [2.2 この手順で作成するもの](#22-この手順で作成するもの)
- [2.3 実施手順](#23-実施手順)
  - [2.3.1 必須パッケージを導入する](#231-必須パッケージを導入する)
  - [2.3.2 作業ディレクトリを作成する](#232-作業ディレクトリを作成する)
  - [2.3.3 環境変数ファイルを作成する](#233-環境変数ファイルを作成する)
  - [2.3.4 既存環境が削除されていることを確認する](#234-既存環境が削除されていることを確認する)
  - [2.3.5 libvirtdを起動・自動起動化する](#235-libvirtdを起動自動起動化する)
  - [2.3.6 defaultネットワークを起動・自動起動化する](#236-defaultネットワークを起動自動起動化する)
  - [2.3.7 作業用サブディレクトリを作成する](#237-作業用サブディレクトリを作成する)
  - [2.3.8 ストレージプールを作成する](#238-ストレージプールを作成する)
  - [2.3.9 インストールISOを配置する](#239-インストールisoを配置する)
- [2.4 完了条件](#24-完了条件)

---

## 2.1 目的

検証を行うための前提パッケージの導入と、共通パラメータ（`env.sh`）、作業ディレクトリ構造、libvirt仮想ネットワークおよびストレージプールを初期化します。

---

## 2.2 この手順で作成するもの

- KVM管理パッケージインストール
- 作業ディレクトリ作成
- 環境変数設定
- libvirtリソース設定
- インストーラISO配置

---

## 2.3 実施手順

### 2.3.1 必須パッケージを導入する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)



```bash
sudo dnf -y install libvirt qemu-kvm virt-install libguestfs-tools-c \
    libvirt-daemon-config-network \
    policycoreutils-python-utils pykickstart xfsprogs curl xorriso \
    openssl openssh-clients
```

### 2.3.2 作業ディレクトリを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
export LAB_ROOT=/data/almalinux9-golden-poc
sudo mkdir -p "${LAB_ROOT}"
```

### 2.3.3 環境変数ファイルを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
cat <<'EOF' | sudo tee "${LAB_ROOT}/env.sh" >/dev/null
# Generic Golden Image PoC: KVMホスト共通パラメータ
export LAB_ROOT=/data/almalinux9-golden-poc
export POOL=almalinux9_golden_pool
export NET=default
export GOLD_VM=gold-base
export GOLD_VM_MAC=52:54:00:11:33:41
export APP_VM=nginx01
export APP_VM_MAC=52:54:00:11:33:51
export ADMIN_USER=admin
export OS_VOL_GOLD=gold-base-os.qcow2
export OS_VOL_APP=nginx01-os.qcow2
export DATA_VOL_APP=nginx01-data.qcow2
export GOLD_IMAGE_V1=${LAB_ROOT}/image/almalinux9-gold-v1.qcow2
export GOLD_IMAGE_V2=${LAB_ROOT}/image/almalinux9-gold-v2.qcow2
export APP_OS_PATH=${LAB_ROOT}/disk/${OS_VOL_APP}
export APP_DATA_PATH=${LAB_ROOT}/disk/${DATA_VOL_APP}
export DATA_LABEL=nginx01-data
export SEED_DIR=${LAB_ROOT}/seed
export SEED_ISO_APP=${SEED_DIR}/nginx01-seed.iso
export INSTALL_ISO=${LAB_ROOT}/iso/AlmaLinux-9.8-x86_64-dvd.iso

# --- イメージ署名・脆弱性検査 ---
# off の間は署名・検査・検証の全工程をスキップする
export ATTEST_ENABLE=off
export SCAN_VM=image-scan
export SCAN_VM_MAC=52:54:00:11:33:61
export SCAN_USER=scanner
export OS_VOL_SCAN=image-scan-os.qcow2
export SCAN_VM_ROOT=/srv/image-scan
export SCAN_KEY=${LAB_ROOT}/keys/${SCAN_VM}_ed25519
export SCAN_REPORT_DIR=${LAB_ROOT}/scan
export SEVERITY_GATE=CRITICAL,HIGH
# warn: 問題を検出しても警告のみで継続 / strict: 検出時に中止
export GATE_MODE=warn
export OSCAP_PROFILE=xccdf_org.ssgproject.content_profile_cis_server_l1
EOF
sudo chmod 0644 "${LAB_ROOT}/env.sh"
```

> [!NOTE]
> KVMホストの再起動等でも同じ値を使えるよう、共通パラメータを `${LAB_ROOT}/env.sh` に保存します。以降は、**KVMホスト上で `LAB_ROOT`、`POOL`、VM名、ディスクパスなどの共通変数を参照するコードブロックに限り**、先頭で `source /data/almalinux9-golden-poc/env.sh` を実行します。

### 2.3.4 既存環境が削除されていることを確認する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

これから作成するリソースと同名のリソースがないことを確認します。

```bash
source /data/almalinux9-golden-poc/env.sh

for VM in "${APP_VM}" "${GOLD_VM}" "${SCAN_VM}"; do
  if sudo virsh dominfo "${VM}" >/dev/null 2>&1; then
    echo "VMが残っています。[09. クリーンアップ](09-cleanup.md) の手順を実施してください: ${VM}" >&2
    exit 1
  fi
done

if sudo virsh pool-info "${POOL}" >/dev/null 2>&1; then
  echo "ストレージプールが残っています。[09. クリーンアップ](09-cleanup.md) の手順を実施してください: ${POOL}" >&2
  exit 1
fi

sudo virsh list --all
find "${LAB_ROOT}" -maxdepth 2 -type f -printf '%p\n' 2>/dev/null | sort
```

> [!NOTE]
> 上記でVM・プールが検出されなければ、既存環境は削除済み（または未作成）です。データディスクの中身まで確実に消したい場合は、[09. クリーンアップ](09-cleanup.md) の削除手順を実施してから再度この確認を行ってください。

### 2.3.5 libvirtdを起動・自動起動化する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
sudo systemctl enable --now libvirtd
sudo systemctl is-active libvirtd
```

### 2.3.6 `default`ネットワークを起動・自動起動化する

```bash
source /data/almalinux9-golden-poc/env.sh

if ! sudo virsh net-info "${NET}" >/dev/null 2>&1; then
  echo "ERROR: libvirtネットワーク ${NET} が存在しません。libvirt-daemon-config-networkの導入状態を確認してください。" >&2
  exit 1
fi

if [ "$(sudo virsh net-info "${NET}" | awk '/^Active:/ {print $2}')" != "yes" ]; then
  sudo virsh net-start "${NET}"
fi
sudo virsh net-autostart "${NET}"
sudo virsh net-info "${NET}"
sudo virsh net-list --all
```

`Active: yes` かつ `Autostart: yes` であることを確認します。

### 2.3.7 作業用サブディレクトリを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh
sudo mkdir -p ${LAB_ROOT}/{iso,ks,disk,image,backup,seed,bin,scan,gpg,cache}
sudo chown -R "$(id -un):$(id -gn)" ${LAB_ROOT}
chmod 700 ${LAB_ROOT}/gpg
df -h /
```

`/` の空き容量は最低 30GiB、推奨 60GiB 以上とします。

### 2.3.8 ストレージプールを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)


```bash
source /data/almalinux9-golden-poc/env.sh
sudo virsh pool-define-as ${POOL} dir --target ${LAB_ROOT}/disk 2>/dev/null || true
sudo virsh pool-start ${POOL} 2>/dev/null || true
sudo virsh pool-autostart ${POOL}
sudo virsh pool-info ${POOL}
```

### 2.3.9 インストールISOを配置する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)


AlmaLinux 9 DVD ISO を `${LAB_ROOT}/iso/` に配置します。

```bash
source /data/almalinux9-golden-poc/env.sh
ls -lh ${LAB_ROOT}/iso/
test -f "${INSTALL_ISO}"
```

---

## 2.4 完了条件

1. `libvirtd` が `active` 状態で稼働していること。
2. `default` 仮想ネットワークが `Active: yes`、`Autostart: yes` であること。
3. libvirtストレージプール `almalinux9_golden_pool` が定義され、`Active: yes`、`Autostart: yes` であること。
4. `/data/almalinux9-golden-poc/env.sh` が作成され、パラメータが正しく読み込めること。
5. `${INSTALL_ISO}`（DVD ISOファイル）が存在すること。
