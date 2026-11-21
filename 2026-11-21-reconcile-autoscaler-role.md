# KubeRay 筆記：reconcileAutoscalerRole 只建立、不更新

日期：2026-11-21  
來源：ray-project/ray#67333 的 review（idle termination 文件，RBAC 段落）  
檢查版本：KubeRay `v1.8.0-rc.0` 與 `master`

## 1. 行為

`ray-operator/controllers/ray/raycluster_controller.go` 的 `reconcileAutoscalerRole`：

```text
沒開 in-tree autoscaling → return
Get Role（name = RayCluster 名稱）
  NotFound → BuildRole() → CheckName() 截斷名稱 → SetControllerReference → Create
  已存在   → 什麼都不做（Create 撞到 AlreadyExists 時只 log「role already exist」）
```

重點：**Role 存在就不會被更新。** `BuildRole` 的規則改了，舊 RayCluster 的 Role 也不會跟著變。

## 2. 目前 BuildRole 的規則（v1.8.0-rc.0）

`ray-operator/controllers/ray/common/rbac.go`：

| apiGroup | resource | verbs | 備註 |
| --- | --- | --- | --- |
| `""` | `pods` | get, list, watch, patch | |
| `""` | `pods/resize` | patch | #3960，in-place Pod resize |
| `ray.io` | `rayclusters` | get, patch, delete | #5210 加了 `delete`，並用 `resourceNames: [cluster.Name]` 限定只能動自己 |

## 3. 會出什麼問題

用舊版 operator 建立的 RayCluster，升級到 v1.8 後才開 `idleTerminationOptions.policy: Delete`：

1. autoscaler 會重新讀 CR 的 `idleTerminationOptions`，所以「事後再開」很自然。
2. `patch` 允許 → 成功加上 `ray.io/idle-termination-cleanup-finalizer`。
3. `DELETE` 被拒 → `403 Forbidden`。
4. Ray 端 `_delete_idle_ray_cluster`（`python/ray/autoscaler/v2/instance_manager/cloud_providers/kuberay/cloud_provider.py`）只把 404 當成功，其他錯誤 `logger.exception` 後下一輪重試 → 無限 loop、cluster 永遠刪不掉。

另一個副作用：#5210 之前的 Role 沒有 `resourceNames`，`patch` 對 namespace 內**所有** RayCluster 都有效。文件裡「autoscaler 不能 suspend/delete 別的 RayCluster」只對 v1.8 建立的 Role 成立。

custom Role（不是 KubeRay 建立、沒有指向這個 RayCluster 的 controller reference）同樣不會被 operator 碰。

## 4. 修正 / 繞過

- kuberay-project/kuberay#5504（截至 2026-11-21 **尚未 merge**）：Role 由這個 RayCluster 控制時，規則和 `BuildRole` 不同就更新；不是 KubeRay 建的 Role 照舊不動。同時修了 Get 沒用 `CheckName` 的問題（名稱 51–53 字元時 Get 永遠找不到 → 每次都走 Create → AlreadyExists，update 路徑也跑不到）。
- 在那之前：
  - 檢查：`kubectl get role <raycluster-name> -o yaml`
  - KubeRay 管理的 Role：刪掉它，operator 下次 reconcile 會用目前的 `BuildRole` 重建。
  - custom Role：自己補上 `rayclusters` 的 `delete`。

## 5. 對文件的影響

PR #67333 的 RBAC 段落要限定成「新的、KubeRay 管理的 Role」，並提醒 custom Role 和 v1.8 之前建立的 RayCluster 要確認有 `delete`。#5504 若進了 v1.8.0 正式版，「v1.8 之前建立」這個 caveat 對 KubeRay 管理的 Role 就不再需要，只剩 custom Role 的提醒。
