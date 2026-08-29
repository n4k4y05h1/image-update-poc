# 08. ロールバック

## 目次
- [8.1 目的](#81-目的)
- [8.2 この手順で作成するもの](#82-この手順で作成するもの)
- [8.3 実施手順](#83-実施手順)
  - [8.3.1 ロールバック手順](#831-ロールバック手順)
- [8.4 完了条件](#84-完了条件)

---

## 8.1 目的

OS更新後に万一問題が発生した場合に備え、退避した旧世代（v1）OSディスクへの迅速なロールバックを行います。

---

## 8.2 この手順で作成するもの

- ロールバック退避ファイル

---

## 8.3 実施手順

### 8.3.1 ロールバック手順

![](https://img.shields.io/badge/%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83-KVM%E3%83%9B%E3%82%B9%E3%83%88-blue?style=for-the-badge)

v2で問題が発生した場合は、VMを停止してv1のバックアップOSディスクへ戻します。`vdb`（データディスク）は変更しません。

```bash
source /data/almalinux9-golden-poc/env.sh
sudo virsh shutdown ${APP_VM}
while [ "$(sudo virsh domstate ${APP_VM})" != "shut off" ]; do sleep 3; done

CURRENT_V2=${APP_OS_PATH}
PREVIOUS_V1="$(ls -t ${APP_OS_PATH}.bak-v1-* | head -1)"
test -n "${PREVIOUS_V1}"
sudo mv "${CURRENT_V2}" "${APP_OS_PATH}.failed-v2-$(date +%Y%m%d-%H%M%S)"
sudo mv "${PREVIOUS_V1}" "${APP_OS_PATH}"
sudo virsh start ${APP_VM}
```

---

## 8.4 完了条件

1. ロールバック手順が理解され、必要に応じて即座にv1へ復元できる状態にあること。
2. 最終チェックリストの全項目が確認済みであること。
3. 本番導入時の運用要件（署名鍵管理、CI/CD連携、セキュリティゲート等）が整理されていること。
