# 01. 概要とシステム構成

## 目次
- [1.1 目的](#11-目的)
- [1.2 実施内容](#12-実施内容)
- [1.3 パラメータ一覧](#13-パラメータ一覧)
  - [1.3.1 ホスト共通パラメータ](#131-ホスト共通パラメータ)
  - [1.3.2 VMパラメータ](#132-vmパラメータ)
- [1.4 システム構成図](#14-システム構成図)
- [1.5 使用ディスク一覧](#15-使用ディスク一覧)
- [1.6 スキャン・署名構成図](#16-スキャン署名構成図)
- [1.7 SSH鍵一覧](#17-ssh鍵一覧)

---

## 1.1 目的

ゴールデンイメージの作成とOSディスク差し替えによるOS更新・ロールバックの一連のサイクルを確認することを目的とします。

## 1.2 実施内容

以下の手順で実施します。

1. **[02. KVMホストのセットアップ](02-kvm-setup.md)**
   - 必須パッケージ導入
   - libvirtネットワーク・ストレージプールの初期化
2. **[03. スキャン・署名環境の準備](03-scan-and-sign-setup.md)**
   - 専用スキャンVMの構築
   - Trivy/OpenSCAP/GPG検査スクリプトの整備
3. **[04. メンテナンスVMの構築](04-build-gold-base.md)**
   - メンテナンスVM構築
   - 初期クリーンアップ
4. **[05. v1 ゴールデンイメージの作成と検証](05-create-gold-image-v1.md)**
   - ゴールデンイメージ作成
   - 配布前検証、署名・検査
5. **[06. 業務VMの構築・初期設定・動作確認](06-deploy-nginx01.md)**
   - v1イメージからのOSディスク展開
   - 永続データディスク初期化
   - NoCloudシードISO作成
   - VM起動
   - 動作確認
6. **[07. v2イメージ作成とOSディスク差し替え](07-update-to-v2.md)**
   - v2ゴールデンイメージ作成
   - OSイメージ差し替え
   - 更新後の動作検証
7. **[08. ロールバック](08-rollback.md)**
   - v1へのロールバック手順
8. **[09. クリーンアップ](09-cleanup.md)**
   - 検証完了後のVM・ディスク・プール・作業ディレクトリの完全削除と原状復帰


## 1.3 パラメータ一覧

### 1.3.1 ホスト共通パラメータ

| 項目 | 値 |
| --- | --- |
| 作業ルート | `/data/almalinux9-golden-poc` |
| libvirtネットワーク | `default` |
| ストレージプール | `almalinux9_golden_pool` |
| OS | CentOS Stream 9 |


### 1.3.2 VMパラメータ

| 項目 | ゴールデンVM（`gold-base`） | 業務VM（`nginx01`） | スキャンVM（`image-scan`） |
| --- | --- | --- | --- |
| 名前 | `gold-base` | `nginx01` | `image-scan` |
| メモリ | 4096MiB | 2048MiB | 4096MiB |
| vCPU | 2vCPU | 2vCPU | 2vCPU |
| MACアドレス | `52:54:00:11:33:41` | `52:54:00:11:33:51` | `52:54:00:11:33:61` |
| IPアドレス | DHCP | DHCP | DHCP |
| OS | AlmaLinux 9.8 | AlmaLinux 9.8 | AlmaLinux 9.8 |
| OSディスク（vda） | `gold-base-os.qcow2`（40GiB） | `nginx01-os.qcow2` | `image-scan-os.qcow2`（60GiB） |
| データディスク（vdb） | なし | `nginx01-data.qcow2`（20GiB）、XFSラベル `nginx01-data`、マウント先 `/data` | なし |
| VM固有設定（sda） | なし | `nginx01-seed.iso`。NoCloud、ボリュームラベル `cidata`。ホスト名・DHCP・SSH鍵を保持 | なし |

## 1.4 システム構成図

```mermaid
flowchart TB
  subgraph host["KVMホスト"]
    goldvm["gold-base<br>Kickstartで構築するメンテナンスVM"]
    v1["almalinux9-gold-v1.qcow2<br>配布用ゴールデンイメージ"]
    v2["almalinux9-gold-v2.qcow2<br>更新後の配布用ゴールデンイメージ"]
    dataqcow["nginx01-data.qcow2<br>永続データ用QCOW2"]
    seediso["nginx01-seed.iso<br>VM固有NoCloudシードISO"]
    subgraph appvm["nginx01"]
      os["vda: OS領域<br>v1 / v2からforkしたQCOW2"]
      data["vdb: データ領域<br>XFS label=nginx01-data<br>/data"]
      seed["sda: CD-ROM<br>NoCloud cidata"]
    end
  end
  goldvm -->|"停止中のディスクを複製・sysprep"| v1
  v1 -->|"fork / qemu-img convert"| os
  goldvm -->|"起動し dnf update + jq"| goldvm
  goldvm -->|"停止中のディスクを複製・sysprep"| v2
  v2 -->|"停止中に vda のみ差し替え"| os
  dataqcow -->|"接続・更新対象外"| data
  seediso -->|"常設・VM固有設定を供給"| seed
  data -->|"Webコンテンツを保持"| data
```

## 1.5 使用ディスク一覧

| ディスク | ファイル | サイズ | 接続先・用途 |
| --- | --- | --- | --- |
| ゴールデンVM OS | `gold-base-os.qcow2` | 40GiB | `gold-base:vda`。継続利用する保守用OSディスク |
| 業務VM OS | `nginx01-os.qcow2` | 複製元と同容量 | `nginx01:vda`。ゴールデンイメージから複製し、更新のたびに差し替える |
| 業務VM データ | `nginx01-data.qcow2` | 20GiB | `nginx01:vdb`。XFSラベル `nginx01-data`、`/data`にマウント。更新対象外の永続データ |
| 業務VM シードISO | `nginx01-seed.iso` | - | `nginx01:sda`（CD-ROM）。NoCloud、ホスト名・SSHホスト鍵・ネットワーク設定を保持 |
| 配布イメージ v1 | `almalinux9-gold-v1.qcow2` | - | `gold-base`から作成した配布用ゴールデンイメージ（世代1） |
| 配布イメージ v2 | `almalinux9-gold-v2.qcow2` | - | `gold-base`から作成した配布用ゴールデンイメージ（世代2） |
| スキャンVM OS | `image-scan-os.qcow2` | 60GiB | `image-scan:vda`。検査・署名専用。業務VMのデータを保持しません。 |

## 1.6 スキャン・署名構成図

| 項目 | 値 |
| --- | --- |
| イメージ署名 | GPG detached signature（マニフェスト署名）|
| 脆弱性・構成検査 | Trivy（OS脆弱性証跡）＋OpenSCAP（構成検査）|
| 専用スキャンVM | KVMホストからQCOW2を転送し、検査・署名・成果物返却を担当 |


```mermaid
flowchart LR
  subgraph kvm["KVMホスト"]
    image["配布イメージ<br>almalinux9-gold-v1/v2.qcow2"]
    submit["scan-image.sh<br>転送・検査・検証・成果物回収"]
    result["scan/<br>マニフェスト・署名・検査レポート・実行ログ"]
  end
  subgraph scanner["専用スキャンVM image-scan"]
    receive["incoming/<br>QCOW2受領"]
    attest["image-attest.sh<br>検査・署名"]
    inspect["読み取り専用展開<br>guestmount"]
    trivy["Trivy fs<br>AlmaLinux 9のOS脆弱性検査"]
    oscap["OpenSCAP<br>構成検査"]
    gpg["GnuPG<br>マニフェスト署名・検証"]
    verify["image-verify.sh<br>署名・ハッシュ・合否検証"]
    reports["reports/<br>検査レポート・署名"]
  end
  image --> submit
  submit -->|"SCP"| receive
  submit -->|"SSHで起動"| attest
  receive --> attest
  attest --> inspect
  inspect --> trivy
  inspect --> oscap
  trivy --> gpg
  oscap --> gpg
  gpg --> reports
  reports -->|"SCPで回収"| result
  reports --> verify
  submit -->|"SSHで検証起動"| verify
  receive --> verify
  verify -->|"SSH標準出力をteeで回収<br>verify.log"| result
```

## 1.7 SSH鍵一覧

| 鍵 | 保管場所 | 用途 | 対象 |
| --- | --- | --- | --- |
| 管理者用ED25519鍵（秘密鍵） | KVMホスト `${LAB_ROOT}/keys/${ADMIN_USER}_ed25519` | 管理者ユーザーの公開鍵認証によるSSHログイン | `gold-base`・`nginx01` 共通 |
| 管理者用ED25519鍵（公開鍵） | KVMホスト `${LAB_ROOT}/keys/${ADMIN_USER}_ed25519.pub`。Kickstart（`gold-base`）とNoCloud user-data（`nginx01`）経由で配布 | 各VMの`authorized_keys`に登録 | `gold-base`・`nginx01` 共通 |
| `gold-base`のSSHホスト鍵 | `gold-base`のOSディスク内でcloud-init/sshdが生成 | `gold-base`のホスト認証 | `gold-base`専用。cloud-init状態により再起動毎に変わりうるため、接続前に`ssh-keygen -R`が必要 |
| `nginx01`のSSHホスト鍵 | シードISO内の`user-data`（`${SEED_WORK}/ssh_host_ed25519_key`から注入） | `nginx01`のホスト認証 | `nginx01`専用。OSディスク（vda）を差し替えても同一の鍵を維持 |
| スキャンVM接続用ED25519鍵 | KVMホスト `${SCAN_KEY}` と `image-scan` の`scanner`ユーザーの`authorized_keys` | QCOW2・検査レポートのSCP転送と、スキャンVM上での署名検証 | `image-scan`専用。署名秘密鍵ではなく、転送・リモート実行用の鍵です。 |

