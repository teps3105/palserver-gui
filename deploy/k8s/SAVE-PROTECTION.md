# 帕魯存檔資料保護配置（palserver-gui namespace）

範圍：兩個 PV——存檔卷（50Gi，`pvc-c2a582c7-4389-4e47-92f7-8366b5505f40`）與 agent 卷（10Gi，`pvc-d9b1ac6b-e497-4e66-8ce7-da1372a81155`）。
本文記錄備份機制、reclaimPolicy 評估結論與調整步驟、以及 PV 目錄舊名的遷移備忘。
實際叢集形態：namespace `palserver-gui`，StatefulSet `palworld-game-server-wine`，Deployment `palserver-agent`。

## 1. 存檔卷自動備份

兩層互補：

| 層 | 機制 | 覆蓋情境 |
|---|---|---|
| agent 內建 | `BackupScheduler`（已啟用，30 分鐘、keep 20、skipWhenEmpty），把世界 tar 到 agent PVC 的 `instances/<id>/backups/` | 伺服器運行中且有玩家 |
| 卷層級 | `save-backup-cronjob.yaml` 的 CronJob `palworld-save-volume-backup`（每小時 XX:17、keep 24、唯讀掛存檔卷） | 伺服器停止與無玩家的空窗；輸出至 agent PVC 的 `save-backups/` |

agent 內建備份在伺服器停止（`略過:伺服器未在運作中`）與無玩家（`略過:沒有玩家在線上`）時刻意略過——停機期間正是手動改檔、最容易弄壞存檔的時段，由卷層級 CronJob 補上。啟用配置存於
`/agent-data/instances/<id>/backup-schedule.json`（實例 ID 為準，勿手改檔名）。

同一份 `save-backup-cronjob.yaml` 內含手動觸發的 `palworld-save-restore-check`
Job：解開最新備份、逐檔 md5 比對存檔卷，作為「備份可還原」的核對證據。
伺服器運行中比對時 diff 屬預期（存檔持續寫入）；停止狀態下應完全一致。

### 實跑驗證步驟

```sh
# 部署（apply 前先 kubectl diff -f 確認只新增資源）
kubectl apply -f save-backup-cronjob.yaml

# 觸發一次備份實跑
kubectl -n palserver-gui delete job save-backup-test --ignore-not-found
kubectl -n palserver-gui create job --from=cronjob/palworld-save-volume-backup save-backup-test
kubectl -n palserver-gui wait --for=condition=complete job/save-backup-test --timeout=10m
kubectl -n palserver-gui logs job/save-backup-test          # 應輸出 ok: /agent-data/save-backups/world-*.tar.gz

# 確認備份檔
kubectl -n palserver-gui exec deploy/palserver-agent -- ls -lh /agent-data/save-backups

# 還原核對（重跑先刪）
kubectl -n palserver-gui delete job palworld-save-restore-check --ignore-not-found
kubectl apply -f save-backup-cronjob.yaml
kubectl -n palserver-gui wait --for=condition=complete job/palworld-save-restore-check --timeout=10m
kubectl -n palserver-gui logs job/palworld-save-restore-check
```

驗證記錄（2026-12-02）：備份實跑 `world-20261202T053410Z.tar.gz`（11.9M、71 檔，
與存檔卷 find 同條件計數 71 一致，無 backup/、無 .bak 成員）；還原核對 13 match /
58 diff（運行中寫入屬預期）；兩 PV 已 Retain；pod 全程無重啟。完整證據在
`.tmp/palworld-save-protection-evidence.md`（暫存檔，不入版控）。

## 2. reclaimPolicy：Retain（已完成）

兩個 PV 皆 local-path 動態供應，原預設 `Delete`：任何人刪除 PVC（清理 namespace、
誤操作）會連同 PV 與整個世界存檔一起被清掉，不可回收。已 patch 為 `Retain`——刪
PVC 後 PV 轉 `Released`，host 目錄與存檔保留，需人工介入才會釋放。代價：PV 物件
不自動消失，清運須手動，屬可接受的保護成本。patch 只改 PV spec，不重啟 pod。

```sh
# 由 claim 反查 PV 名稱（勿手填）
SAVE_PV=$(kubectl -n palserver-gui get pvc palworld-data-palworld-game-server-wine-0 -o jsonpath='{.spec.volumeName}')
AGENT_PV=$(kubectl -n palserver-gui get pvc palserver-agent-data -o jsonpath='{.spec.volumeName}')
kubectl patch pv "$SAVE_PV" -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
kubectl patch pv "$AGENT_PV" -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
kubectl get pv   # 兩筆 POLICY 應顯示 Retain
```

Retain 之後釋放的 PV 要重接回新 PVC 時：清掉 `spec.claimRef`（uid/`resourceVersion`
為 null 亦可）即可回 `Available` 供新 PVC 綁定，host 目錄資料不動。

## 3. PV 目錄舊名記錄（palworld-manager）

兩個 PV 的 host 目錄都沿用舊命名段 `_palworld-manager_`（歷史部署實例名
PalworldManager，與現行 PVC 名不一致）：

```
/var/lib/rancher/k3s/storage/pvc-c2a582c7-..._palworld-manager_palworld-data-palworld-game-server-wine-0
/var/lib/rancher/k3s/storage/pvc-d9b1ac6b-..._palworld-manager_palserver-agent-data
```

本項**不單獨動**：改目錄名等於搬存檔，須停機搬移並重接 PV。已記錄在案，隨下次
儲存遷移一併處理。

## 4. 備忘

- `agent-deployment.yaml` 與 `game-server-statefulset.yaml` 是早期範本（namespace
  `palserver`），與現行叢集（`palserver-gui`、wine runtime、由 agent k8s driver 依
  instances.json 動態管理）不符，勿直接 apply；本檔的 `save-backup-cronjob.yaml`
  是唯一對準現行叢集的清單。
- StatefulSet 的 `volumeClaimTemplates` 宣告與實際 PVC 一致（50Gi），由 agent driver
  佈署時就帶正確大小。
- CronJob 的排除寫法（`find -prune` 產生清單再 `tar -T`）已在 busybox:1.36 實測：
  `tar -T FILE` 支援、`\( -name backup \) -type d -prune` 正確剪掉子樹。
- 備份檔與 agent PVC 同為 local-path、同一節點的磁碟；整個節點磁碟損毀時兩者一起
  失去。需要異地保護時，另行把 `save-backups/` 與 `instances/*/backups/` 複製到節點外。
- 之後新建的 PVC 若要預設 Retain，可另建 `reclaimPolicy: Retain` 的 StorageClass；
  現有兩個 PV 已用 patch 調整完成。
