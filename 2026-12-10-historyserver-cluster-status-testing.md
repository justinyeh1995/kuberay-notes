# KubeRay 筆記：手動測 History Server `/api/cluster_status`

日期：2026-12-10  
來源：`fix/historyserver-pg-resource-usage` 分支（commit 6cfd0bbf，placement group 資源併入 cluster_status usage）  
參考文件：`historyserver/docs/set_up_historyserver.md`

> 備註：#4399 跟這個無關，那是 RayJob SidecarMode 的 `SidecarSubmitterRestart` feature gate PR。

## 1. 環境準備

**kind node 至少要用 v1.35.0。**（repo 文件裡寫的 v1.29.0 不夠新）

```bash
cd ~/review-pr/kuberay

kind create cluster --image=kindest/node:v1.35.0
# 部署 operator：照 ray-operator/DEVELOPMENT.md 走

kubectl apply -f historyserver/config/rustfs.yaml
kubectl -n rustfs-dev port-forward svc/rustfs-service 9001:9001 9000:9000   # 另開一個 terminal

make -C historyserver localimage-build
kind load docker-image historyserver:v0.1.0
kind load docker-image collector:v0.1.0

kubectl apply -f historyserver/config/service_account.yaml
```

## 2. 在本機跑 history server（改 code 時重編比較快）

```bash
cd historyserver && make buildhistoryserver
export S3_REGION=test S3_ENDPOINT=localhost:9000 S3_BUCKET=ray-historyserver \
  AWS_ACCESS_KEY_ID=rustfsadmin AWS_SECRET_ACCESS_KEY=rustfsadmin AWS_SESSION_TOKEN= \
  S3FORCE_PATH_STYLE=true S3DISABLE_SSL=true
./output/bin/historyserver --storage-backend=s3 --use-kubernetes-proxy=true --enable-live-clusters=true
```

也可以改用 cluster 內的 history server：`kubectl apply -f historyserver/config/historyserver.yaml`，再 `kubectl port-forward svc/historyserver 8080:30080`。

## 3. 送出 RayJob

```bash
kubectl apply -f historyserver/config/rayjob.yaml
```

`config/rayjob.yaml` 本身就會建一個 detached placement group `test_pg`（`{"CPU": 0.5}`），剛好可以用來驗 PG 相關的修改。

## 4. 叢集還活著時：先拿 Ray 自己的輸出

live session 會直接轉發到 Ray Dashboard，所以這份就是 Ray 實際的結果，拿來當比對基準。叢集會在 job 結束後 30 秒被刪掉，要在那之前打。

```bash
curl -c ~/cookies.txt "http://localhost:8080/enter_cluster/default/rayjob/rayjob-historyserver/live"
curl -s -b ~/cookies.txt "http://localhost:8080/api/cluster_status?format=1" | jq -r .data.clusterStatus > /tmp/live.txt

# 也可以直接在 head pod 跑 ray status 對照
HEAD=$(kubectl get pod -l ray.io/node-type=head -o name | head -1)
kubectl exec $HEAD -c ray-head -- ray status
```

## 5. 叢集關掉後：打 dead cluster 版本（history server 自己重建的部分）

```bash
kubectl wait rayjob/rayjob-historyserver --for=jsonpath='{.status.jobStatus}=SUCCEEDED' --timeout=5m
# 等 30s TTL，或直接 kubectl delete -f historyserver/config/rayjob.yaml 觸發上傳

curl -s "http://localhost:8080/clusters" | jq          # 找出 sessionName
SESSION="session_xxxx"
curl -c ~/cookies.txt "http://localhost:8080/enter_cluster/default/rayjob/rayjob-historyserver/$SESSION"

curl -s -b ~/cookies.txt "http://localhost:8080/api/cluster_status?format=1" | jq -r .data.clusterStatus > /tmp/dead.txt
curl -s -b ~/cookies.txt "http://localhost:8080/api/cluster_status" | jq     # 不帶 format：目前只回空資料（router.go 裡有 TODO）

diff /tmp/live.txt /tmp/dead.txt
```

**要確認的地方（PG 修改）：**

- Usage 區塊不應該再出現 `CPU_group_<pg_id>`、`CPU_group_0_<pg_id>` 這類一行一行的資源。
- CPU 那行應該要跟 `ray status` 一樣，把 reservation 標在旁邊，例如 `0.5/2.0 CPU (0.5 used of 0.5 reserved in placement groups)`。

要拿到修改前的對照，可以 checkout `HEAD~1` 重編 history server，再打同一個 dead session。資料已經在 RustFS 裡，不用重跑 job。

## 6. 自動化測試

```bash
cd historyserver
go test ./pkg/historyserver/ -run 'TestFormatStatus|TestParsePlacementGroupResource' -v
```

e2e 雖然有 `testLiveClusterStatus` / `testDeadClusterStatus`（`historyserver/test/e2e/historyserver_test.go`），但 `TestHistoryServer` 的 test case 清單裡沒有註冊它們，所以這兩個目前不會跑到。
