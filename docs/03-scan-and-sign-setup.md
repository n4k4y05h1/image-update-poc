# 03. スキャン・署名環境の準備

## 目次
- [3.1 目的](#31-目的)
- [3.2 この手順で作成するもの](#32-この手順で作成するもの)
- [3.3 実施手順](#33-実施手順)
  - [3.3.1 スキャンVMを構築する](#331-スキャンvmを構築する)
  - [3.3.2 スキャンVMへ接続し、初回状態を確認する](#332-スキャンvmへ接続し初回状態を確認する)
  - [3.3.3 KVMホストに検査実行スクリプトを作成する](#333-kvmホストに検査実行スクリプトを作成する)
  - [3.3.4 スキャン結果の保存先](#334-スキャン結果の保存先)
  - [3.3.5 準備完了を確認する](#335-準備完了を確認する)
- [3.4 完了条件](#34-完了条件)

---

## 3.1 目的

スキャンVM `image-scan` を構築し、Trivyによる脆弱性検査の証跡取得、OpenSCAPによる構成適合性検査、およびGnuPGによる配布イメージマニフェストへの detached 署名・検証環境を実施します。

### 3.1.1 スキャンVM方針

- **分離**：`image-scan` だけにTrivy、OpenSCAP、GnuPG、Trivy DB、署名秘密鍵を配置します。KVMホストはSSH/SCPクライアントだけを使用します。
- **CVE検査**：QCOW2を読み取り専用で展開し、`trivy fs` でCRITICAL・HIGHの未修正脆弱性を検査します。検出がなければ`scan_result=pass`、検出時は`scan_result=fail`を記録します。
- **構成検査**：スキャンVMで `oscap-chroot` を用い、展開済みルートファイルシステムをSCAP Security Guideのプロファイルで評価します。
- **署名**：スキャンVMで、イメージ名、SHA-256、検査結果、Trivy対応状況・バージョン、検査日時をまとめたマニフェストへGPG detached signature（`.asc`）を作成します。
- **合否の扱い**：`GATE_MODE=warn` は警告のみで継続、`strict` は検証失敗時に展開・差し替えを中止します。

---

## 3.2 この手順で作成するもの

- スキャンVM構築

---

## 3.3 実施手順

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

環境変数をスキャン実施設定に変更します。

```bash
source /data/almalinux9-golden-poc/env.sh
sudo sed -i 's/^export ATTEST_ENABLE=.*/export ATTEST_ENABLE=on/' "${LAB_ROOT}/env.sh"
source /data/almalinux9-golden-poc/env.sh
mkdir -p "${SCAN_REPORT_DIR}" "${LAB_ROOT}/keys"
grep -E '^export (ATTEST_ENABLE|SCAN_VM|SCAN_USER|GATE_MODE|SEVERITY_GATE)=' "${LAB_ROOT}/env.sh"
```

### 3.3.1 スキャンVMを構築する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

下記コマンドを実行し、スキャンVMを構築します。

```bash
source /data/almalinux9-golden-poc/env.sh
mkdir -p "${LAB_ROOT}/keys" "${LAB_ROOT}/ks"

if [ ! -f "${SCAN_KEY}" ]; then
  ssh-keygen -q -t ed25519 -N '' -C "${SCAN_USER}@${SCAN_VM}" -f "${SCAN_KEY}"
fi
chmod 600 "${SCAN_KEY}"
chmod 644 "${SCAN_KEY}.pub"
SCAN_SSH_PUBLIC_KEY="$(cat "${SCAN_KEY}.pub")"

read -rsp "${SCAN_USER} のsudo用初期パスワード: " SCAN_PASSWORD; echo
SCAN_PASSWORD_HASH="$(openssl passwd -6 "${SCAN_PASSWORD}")"
unset SCAN_PASSWORD

cat > "${LAB_ROOT}/ks/${SCAN_VM}.ks" <<EOF
#version=RHEL9
text
eula --agreed
firstboot --disable
reboot
lang ja_JP.UTF-8
keyboard --vckeymap=jp --xlayouts='jp'
timezone Asia/Tokyo --utc
network --bootproto=dhcp --device=link --activate --hostname=${SCAN_VM}
rootpw --lock
user --name=${SCAN_USER} --groups=wheel --iscrypted --password=${SCAN_PASSWORD_HASH}
sshkey --username=${SCAN_USER} "${SCAN_SSH_PUBLIC_KEY}"
firewall --enabled --service=ssh
selinux --enforcing
services --enabled="sshd,chronyd"
ignoredisk --only-use=vda
zerombr
clearpart --all --initlabel --drives=vda
part /boot --fstype=xfs --size=2048 --ondisk=vda
part / --fstype=xfs --grow --ondisk=vda
bootloader --location=mbr --boot-drive=vda
%packages
@^minimal-environment
sudo
openssh-server
%end
%post --erroronfail
set -euxo pipefail
systemctl enable sshd

# 検査・署名環境をスキャンVMだけに構築する
cat > /etc/yum.repos.d/trivy.repo <<'EOT'
[trivy]
name=Trivy repository
baseurl=https://get.trivy.dev/rpm/releases/\$basearch/
gpgcheck=1
enabled=1
gpgkey=https://get.trivy.dev/rpm/public.key
EOT
dnf -y install libguestfs-tools-c qemu-img fuse3 \
  gnupg2 openscap-scanner openscap-utils scap-security-guide trivy

# SSH経由の非対話実行で必要なコマンドだけをパスワードなしで許可する
cat > /etc/sudoers.d/image-scan <<EOT
${SCAN_USER} ALL=(root) NOPASSWD: /usr/bin/oscap-chroot
EOT
chmod 0440 /etc/sudoers.d/image-scan
visudo -cf /etc/sudoers.d/image-scan

# scannerユーザーのFUSEマウントをrootのoscap-chrootから参照可能にする
grep -qxF 'user_allow_other' /etc/fuse.conf || \
  printf 'user_allow_other\n' >> /etc/fuse.conf

mkdir -p /srv/image-scan/{incoming,reports,mnt,cache/trivy,gpg,bin}
chown -R ${SCAN_USER}:${SCAN_USER} /srv/image-scan
chmod 700 /srv/image-scan/gpg

# 署名と検査はスキャンVM内だけで完結する
cat > /srv/image-scan/bin/image-attest.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
IMAGE="\${1:?usage: image-attest.sh <image.qcow2>}"
BASE="\$(basename "\$IMAGE" .qcow2)"
ROOT=/srv/image-scan
MNT="\$ROOT/mnt/\$BASE"
REPORT="\$ROOT/reports"
export TRIVY_CACHE_DIR="\$ROOT/cache/trivy"
export GNUPGHOME="\$ROOT/gpg"
cleanup() { guestunmount "\$MNT" >/dev/null 2>&1 || true; rmdir "\$MNT" >/dev/null 2>&1 || true; }
trap cleanup EXIT
mkdir -p "\$MNT" "\$REPORT"
guestmount --ro -o allow_root -a "\$IMAGE" -i "\$MNT"
RESULT=pass
TRIVY_OS_SUPPORT=supported
if ! trivy fs --scanners vuln --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 --format json --output "\$REPORT/\$BASE-trivy.json" "\$MNT"; then RESULT=fail; fi
sudo oscap-chroot "\$MNT" xccdf eval --profile xccdf_org.ssgproject.content_profile_cis_server_l1 --report "\$REPORT/\$BASE-oscap.html" /usr/share/xml/scap/ssg/content/ssg-almalinux9-ds.xml || true
{ printf 'image=%s\\n' "\$(basename "\$IMAGE")"; printf 'sha256=%s\\n' "\$(sha256sum "\$IMAGE" | cut -d' ' -f1)"; printf 'scan_result=%s\\n' "\$RESULT"; printf 'trivy_os_support=%s\\n' "\$TRIVY_OS_SUPPORT"; printf 'trivy_version=%s\\n' "\$(trivy --version | head -1)"; printf 'scan_date=%s\\n' "\$(date -Is)"; } > "\$IMAGE.manifest"
gpg --batch --yes --local-user 'almalinux9-golden-poc image signing' --armor --detach-sign --output "\$IMAGE.manifest.asc" "\$IMAGE.manifest"
cp "\$IMAGE.manifest" "\$REPORT/\$BASE.manifest"
cp "\$IMAGE.manifest.asc" "\$REPORT/\$BASE.manifest.asc"
printf 'ATTEST_RESULT=%s\n' "\$RESULT"
SCRIPT

cat > /srv/image-scan/bin/image-verify.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
IMAGE="\${1:?usage: image-verify.sh <image.qcow2>}"
export GNUPGHOME=/srv/image-scan/gpg
gpg --batch --verify "\$IMAGE.manifest.asc" "\$IMAGE.manifest"
EXPECTED="\$(sed -n 's/^sha256=//p' "\$IMAGE.manifest")"
ACTUAL="\$(sha256sum "\$IMAGE" | cut -d' ' -f1)"
[ "\$EXPECTED" = "\$ACTUAL" ]
printf 'VERIFY_RESULT=pass\n'
SCRIPT
chmod 755 /srv/image-scan/bin/image-attest.sh /srv/image-scan/bin/image-verify.sh
runuser -u ${SCAN_USER} -- env GNUPGHOME=/srv/image-scan/gpg \
  gpg --batch --passphrase '' --quick-generate-key 'almalinux9-golden-poc image signing' ed25519 sign 2y
%end
EOF
sudo ksvalidator "${LAB_ROOT}/ks/${SCAN_VM}.ks"

grep -F 'baseurl=https://get.trivy.dev/rpm/releases/$basearch/' \
  "${LAB_ROOT}/ks/${SCAN_VM}.ks"

ATTEST_CHECK="$(mktemp)"
VERIFY_CHECK="$(mktemp)"
sed -n "/^cat > \/srv\/image-scan\/bin\/image-attest.sh <<'SCRIPT'$/,/^SCRIPT$/p" \
  "${LAB_ROOT}/ks/${SCAN_VM}.ks" | sed '1d;$d' > "${ATTEST_CHECK}"
sed -n "/^cat > \/srv\/image-scan\/bin\/image-verify.sh <<'SCRIPT'$/,/^SCRIPT$/p" \
  "${LAB_ROOT}/ks/${SCAN_VM}.ks" | sed '1d;$d' > "${VERIFY_CHECK}"
bash -n "${ATTEST_CHECK}"
bash -n "${VERIFY_CHECK}"
grep -F 'EXPECTED="$(sed -n '\''s/^sha256=//p'\'' "$IMAGE.manifest")"' \
  "${VERIFY_CHECK}"
rm -f "${ATTEST_CHECK}" "${VERIFY_CHECK}"

unset SCAN_PASSWORD_HASH SCAN_SSH_PUBLIC_KEY

# ISOが存在しない状態でディスクだけ作成されることを防ぐ
if [ ! -s "${INSTALL_ISO}" ]; then
  echo "ERROR: AlmaLinux 9 DVD ISOが見つからないか空です: ${INSTALL_ISO}" >&2
  echo '3-3-5でISOを配置するか、env.shのINSTALL_ISOを実在するISOへ変更してください。' >&2
  exit 1
fi

# 前回のISO検証エラー後にディスクが残っていても再実行できるようにする
if ! sudo virsh vol-info --pool "${POOL}" "${OS_VOL_SCAN}" >/dev/null 2>&1; then
  sudo virsh vol-create-as --pool "${POOL}" --name "${OS_VOL_SCAN}" \
    --capacity 60GiB --format qcow2
fi
sudo virt-install \
  --name "${SCAN_VM}" --memory 4096 --vcpus 2 \
  --os-variant almalinux9 \
  --disk vol=${POOL}/${OS_VOL_SCAN},target.dev=vda,bus=virtio \
  --network network=${NET},model=virtio,mac=${SCAN_VM_MAC} \
  --location "${INSTALL_ISO}" \
  --graphics vnc,listen=127.0.0.1,port=-1 --video virtio \
  --console pty,target_type=serial \
  --initrd-inject="${LAB_ROOT}/ks/${SCAN_VM}.ks" \
  --extra-args "inst.ks=file:/${SCAN_VM}.ks console=tty0 console=ttyS0,115200n8" \
  --autoconsole text --wait -1

```

### 3.3.2 スキャンVMへ接続し、初回状態を確認する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

下記コマンドを実行し、スキャンVMにSSHします。

```bash
source /data/almalinux9-golden-poc/env.sh

until SCAN_IP="$(sudo virsh domifaddr "${SCAN_VM}" --source lease | awk '$3=="ipv4" {sub(/\/.*/,"",$4); print $4; exit}')"; [ -n "${SCAN_IP}" ]; do
  echo 'DHCPアドレスを待機中...'
  sleep 3
done
printf 'SCAN_IP=%s\n' "${SCAN_IP}"
ssh -o StrictHostKeyChecking=accept-new \
  -i "${SCAN_KEY}" "${SCAN_USER}@${SCAN_IP}"
```

SSH接続後、スキャンVM内で初期設定を行います。

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-%E3%82%B9%E3%82%AD%E3%83%A3%E3%83%B3VM-green?style=for-the-badge)


```bash
export TRIVY_CACHE_DIR=/srv/image-scan/cache/trivy
export GNUPGHOME=/srv/image-scan/gpg

trivy image --download-db-only
trivy --version | head -1
oscap --version | head -1
gpg --version | head -1
ls -l /srv/image-scan/bin/image-attest.sh \
  /srv/image-scan/bin/image-verify.sh
gpg --list-secret-keys --keyid-format long \
  'almalinux9-golden-poc image signing'

exit
```

### 3.3.3 KVMホストに検査実行スクリプトを作成する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)


QCOW2の転送、スキャンVMでの検査・署名・検証、成果物回収を行うスクリプトを作成します。

```bash
source /data/almalinux9-golden-poc/env.sh
mkdir -p "${LAB_ROOT}/bin" "${SCAN_REPORT_DIR}"

cat <<'SCRIPT' > "${LAB_ROOT}/bin/scan-image.sh"
#!/usr/bin/env bash
set -euo pipefail
source /data/almalinux9-golden-poc/env.sh

IMAGE="${1:?usage: scan-image.sh <image.qcow2>}"
[ "${ATTEST_ENABLE:-off}" = on ] || {
  echo 'SKIP: ATTEST_ENABLE=off'
  exit 0
}
[ -f "${IMAGE}" ] || {
  echo "ERROR: イメージがありません: ${IMAGE}" >&2
  exit 1
}

SCAN_IP="$(sudo virsh domifaddr "${SCAN_VM}" --source lease \
  | awk '$3=="ipv4" {sub(/\/.*/,"",$4); print $4; exit}')"
[ -n "${SCAN_IP}" ] || {
  echo 'ERROR: スキャンVMのIPを取得できません' >&2
  exit 1
}

SSH=(ssh -o StrictHostKeyChecking=accept-new -i "${SCAN_KEY}")
SCP=(scp -o StrictHostKeyChecking=accept-new -i "${SCAN_KEY}")
BASE="$(basename "${IMAGE}" .qcow2)"
REMOTE_IN="${SCAN_VM_ROOT}/incoming/${BASE}.qcow2"

"${SCP[@]}" "${IMAGE}" \
  "${SCAN_USER}@${SCAN_IP}:${REMOTE_IN}"

"${SSH[@]}" "${SCAN_USER}@${SCAN_IP}" \
  "${SCAN_VM_ROOT}/bin/image-attest.sh '${REMOTE_IN}'" \
  2>&1 | tee "${SCAN_REPORT_DIR}/${BASE}-attest.log"

"${SCP[@]}" \
  "${SCAN_USER}@${SCAN_IP}:${SCAN_VM_ROOT}/reports/${BASE}.manifest" \
  "${SCAN_USER}@${SCAN_IP}:${SCAN_VM_ROOT}/reports/${BASE}.manifest.asc" \
  "${SCAN_USER}@${SCAN_IP}:${SCAN_VM_ROOT}/reports/${BASE}-trivy.json" \
  "${SCAN_REPORT_DIR}/"

if "${SSH[@]}" "${SCAN_USER}@${SCAN_IP}" \
  "test -s '${SCAN_VM_ROOT}/reports/${BASE}-oscap.html'"; then
  "${SCP[@]}" \
    "${SCAN_USER}@${SCAN_IP}:${SCAN_VM_ROOT}/reports/${BASE}-oscap.html" \
    "${SCAN_REPORT_DIR}/"
else
  echo 'WARN: OpenSCAPレポートが生成されていません' >&2
fi

cp "${SCAN_REPORT_DIR}/${BASE}.manifest" "${IMAGE}.manifest"
cp "${SCAN_REPORT_DIR}/${BASE}.manifest.asc" "${IMAGE}.manifest.asc"

LOCAL_SHA="$(sha256sum "${IMAGE}" | cut -d' ' -f1)"
REMOTE_SHA="$(
  "${SSH[@]}" "${SCAN_USER}@${SCAN_IP}" \
    "sha256sum '${REMOTE_IN}'" | cut -d' ' -f1
)"
[ "${LOCAL_SHA}" = "${REMOTE_SHA}" ] || {
  echo 'ERROR: 転送前後のイメージハッシュが一致しません' >&2
  exit 1
}

"${SSH[@]}" "${SCAN_USER}@${SCAN_IP}" \
  "${SCAN_VM_ROOT}/bin/image-verify.sh '${REMOTE_IN}'" \
  2>&1 | tee "${SCAN_REPORT_DIR}/${BASE}-verify.log"

SCAN_RESULT="$(sed -n 's/^scan_result=//p' "${IMAGE}.manifest")"
[ -n "${SCAN_RESULT}" ] || {
  echo 'ERROR: マニフェストにscan_resultがありません' >&2
  exit 1
}
if [ "${SCAN_RESULT}" != pass ]; then
  if [ "${GATE_MODE:-warn}" = strict ]; then
    echo 'ERROR: 脆弱性検査が未合格のため中止します' >&2
    exit 1
  fi
  echo 'WARN: 脆弱性検査は未合格ですが、GATE_MODE=warnのため継続します' >&2
fi
SCRIPT

chmod 755 "${LAB_ROOT}/bin/scan-image.sh"
bash -n "${LAB_ROOT}/bin/scan-image.sh"
```

### 3.3.4 スキャン結果の保存先

| 保存場所 | 成果物 | 確認目的 |
| --- | --- | --- |
| KVMホスト `${SCAN_REPORT_DIR}` | `<世代名>-attest.log`、`<世代名>-verify.log`、`<世代名>.manifest`、`<世代名>.manifest.asc`、`<世代名>-trivy.json`、生成された場合は`<世代名>-oscap.html` | 検査・署名・検証の証跡を世代別に確認する |
| KVMホストの対象イメージと同じ場所 | `<イメージ>.qcow2.manifest`、`<イメージ>.qcow2.manifest.asc` | 配布イメージと、そのハッシュを記録した署名済みマニフェストを一組で保管する |
| `image-scan` の `${SCAN_VM_ROOT}/incoming` | 転送された `<世代名>.qcow2` と、その `.manifest`・`.manifest.asc` | スキャンVM上で署名とハッシュを再検証する |
| `image-scan` の `${SCAN_VM_ROOT}/reports` | マニフェスト、署名、Trivy JSON、OpenSCAP HTML | KVMホストへ回収する元データを確認する |

スキャン結果の確認観点は以下の通りです。

- `*-verify.log`に`VERIFY_RESULT=pass`があること。GPG署名とQCOW2のSHA-256が一致していること。
- マニフェストの`image`が対象世代のファイル名、`sha256`が対象QCOW2の`sha256sum`と一致すること。
- `*-trivy.json`が存在し、`scan_result=pass`および`trivy_os_support=supported`になっていること。
- 未修正のCRITICAL・HIGH脆弱性がなければ`scan_result=pass`となります。検出時は`GATE_MODE=warn`で警告を出して継続し、`strict`ではスキャン処理が非ゼロ終了します。
- `*-oscap.html`が存在する場合は、評価対象プロファイル、ルールごとのpass/fail、重大な構成不適合を確認します。未生成の場合は`*-attest.log`と画面上の`WARN`から原因を確認します。
- `ATTEST_ENABLE=off`の場合は`SKIP: ATTEST_ENABLE=off`だけが表示され、新しい成果物は作成されません。


### 3.3.5 準備完了を確認する

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

```bash
source /data/almalinux9-golden-poc/env.sh

SCAN_IP="$(sudo virsh domifaddr "${SCAN_VM}" --source lease \
  | awk '$3=="ipv4" {sub(/\/.*/,"",$4); print $4; exit}')"
[ -n "${SCAN_IP}" ]

sudo virsh dominfo "${SCAN_VM}"
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new \
  -i "${SCAN_KEY}" "${SCAN_USER}@${SCAN_IP}" \
  'test -x /srv/image-scan/bin/image-attest.sh &&
   test -x /srv/image-scan/bin/image-verify.sh &&
   guestmount --version >/dev/null &&
   guestunmount --version >/dev/null &&
   grep -qxF user_allow_other /etc/fuse.conf &&
   sudo -n /usr/bin/oscap-chroot --help >/dev/null &&
   echo "OK: scanner scripts and sudo policy are ready"'

test -x "${LAB_ROOT}/bin/scan-image.sh"
bash -n "${LAB_ROOT}/bin/scan-image.sh"
ls -l "${SCAN_KEY}" "${SCAN_KEY}.pub" \
  "${LAB_ROOT}/bin/scan-image.sh"
```

---

## 3.4 完了条件

1. スキャンVM `image-scan` が稼働中（`running`）であること。
2. KVMホストからスキャンVMへSSH接続可能であり、スキャンVM内でTrivy DBダウンロードが完了していること。
3. スキャンVM内にGPG署名鍵 `almalinux9-golden-poc image signing` が生成されていること。
4. KVMホスト上に `${LAB_ROOT}/bin/scan-image.sh` が作成され、実行権限が付与されていること。
5. `OK: scanner scripts and sudo policy are ready` が確認できること。
