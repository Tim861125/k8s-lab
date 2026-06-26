# Kubernetes 練習進度（用本專案實作）

給初學者的闖關式教學。每一關都有「目標 → 動手做 → 驗收」。
**重點不是把指令貼完,而是每關的「驗收」你都能解釋為什麼。**

前置工具（先確認裝好）:
```bash
docker version      # 容器引擎
minikube version    # 本機單節點 k8s
kubectl version --client
```
啟動叢集:
```bash
minikube start
kubectl get nodes   # 看到一個 Ready 的節點就成功
```

---

## 階段 0:先看懂 app 本身(還沒碰 k8s)

**目標**:理解「前端打後端、後端存在記憶體」這件事,之後 k8s 出問題才知道是 app 還是部署的問題。

動手做(開兩個終端機):
```bash
# 終端機 A
cd backend && bun install && bun run dev

# 終端機 B
cd frontend && bun install && bun run dev
```
打開 http://localhost:5173,新增/刪除幾筆 todo。

**驗收**:
- 把 backend(終端機 A)關掉再開,你剛剛新增的 todo 不見了 → 因為資料存在記憶體。記住這個現象,後面 Pod 重啟會再遇到。
- 用 `curl localhost:3000/health` 看到 `{"status":"ok"}`。

---

## 階段 1:把兩個服務打包成 Docker image

**目標**:k8s 跑的是 image,不是原始碼。先學會 build。

關鍵:讓 minikube **用它自己的 Docker**,這樣 build 出來的 image 叢集才看得到(不用推 registry)。
```bash
eval $(minikube docker-env)   # 只在「這個終端機」生效,關掉就要重下

cd backend  && docker build -t k8s-demo-backend:latest .
cd ../frontend && docker build -t k8s-demo-frontend:latest .

docker images | grep k8s-demo   # 應該看到兩個 image
```

**驗收**:能說出為什麼 deployment.yaml 裡是 `imagePullPolicy: IfNotPresent`(本機已有就不去外面拉)。

> 之後每次改完程式碼,都要回到這一關「重 build image」,k8s 才會看到新版本。

---

## 階段 2:第一個 Pod(理解最小單位)

**目標**:Pod 是 k8s 最小執行單位。先手動跑一個,感受它。
```bash
kubectl run test-backend --image=k8s-demo-backend:latest --image-pull-policy=IfNotPresent --port=3000

kubectl get pods            # 看狀態 Running
kubectl logs test-backend   # 看 app 啟動 log
kubectl describe pod test-backend   # 看事件、調度到哪個節點
```
連進去摸摸看:
```bash
kubectl port-forward pod/test-backend 3000:3000
# 另開終端機:curl localhost:3000/health
```

**驗收**:刪掉它 `kubectl delete pod test-backend`,確認它**不會自己回來**(沒有 controller 在管它)。這就是下一關 Deployment 要解決的事。

---

## 階段 3:Deployment(自我修復 + 多副本)

**目標**:用宣告式 YAML 管理 Pod,壞了會自動拉回。

本專案已經寫好 manifest:`backend/k8s/deployment.yaml`(replicas: 2)。
```bash
kubectl apply -f backend/k8s/deployment.yaml
kubectl get pods -l app=k8s-demo-backend -w   # -w 即時觀察,Ctrl+C 離開
```

**實驗(最重要的一關)**:
```bash
# 手動殺掉其中一個 Pod
kubectl delete pod <貼上其中一個 pod 名稱>
kubectl get pods -l app=k8s-demo-backend   # 觀察它自動長出新的
```

**驗收**:
- 看懂 deployment.yaml 裡 `selector.matchLabels` 和 `template.metadata.labels` 為什麼要一致(Deployment 靠 label 認得自己的 Pod)。
- 你殺掉的那個 Pod 上的 todo 資料也跟著沒了(呼應階段 0)。

---

## 階段 4:Service(穩定的內部入口)

**目標**:Pod 的 IP 會變,Service 給一個固定的名字/IP 做負載平衡。

backend 是 **ClusterIP**(只給叢集內部用):
```bash
kubectl apply -f backend/k8s/service.yaml
kubectl get svc k8s-demo-backend

# ClusterIP 外面連不到,要 port-forward 才能在本機測
kubectl port-forward svc/k8s-demo-backend 3000:3000
# 另開終端機:curl localhost:3000/api/todos
```

**驗收**:看懂 service.yaml 的 `targetPort: http` 對應到 deployment 裡 `ports.name: http`(用名字而不是數字串接)。

---

## 階段 5:NodePort 讓前端對外

**目標**:ClusterIP 進不來,NodePort 開一個節點上的固定 port 給瀏覽器。

frontend 用 **NodePort 30080**:
```bash
kubectl apply -f frontend/k8s/
kubectl get svc k8s-demo-frontend

minikube service k8s-demo-frontend   # 自動開瀏覽器(minikube 需要這層轉送)
```

**驗收**:畫面打開了,但 todo **載不出來 / 報錯**——這是正常的,因為前端還在打 `localhost:3000`。這正是下一關要解的雷。

---

## 階段 6:串接前後端(踩 build-time 環境變數的雷)⚠️

**目標**:理解 Vite 的 `VITE_API_BASE_URL` 是**在 build 時寫死進 image** 的,不是執行時才讀。

問題:前端打的後端網址,在階段 1 build 時就固定成 `http://localhost:3000` 了,在瀏覽器裡指的是「使用者的電腦」,不是叢集裡的 backend。

最簡單的練習解法——讓瀏覽器透過 port-forward 連到後端,保持預設值即可:
```bash
kubectl port-forward svc/k8s-demo-backend 3000:3000
# 維持開著,再回階段 5 的前端頁面操作,todo 就會通了
```

進階解法(體會「改網址要重 build」):
```bash
cd frontend
# 例如改成走相對路徑 /api,再由 nginx 代理到後端 service
echo 'VITE_API_BASE_URL=' > .env       # 之後可搭配修改 nginx.conf 做反向代理
eval $(minikube docker-env)
docker build -t k8s-demo-frontend:latest .
kubectl rollout restart deploy/k8s-demo-frontend   # 用新 image 重啟
```

**驗收**:能用一句話解釋「為什麼前端改後端網址必須重新 build image,改 Pod 的環境變數沒用」。

---

## 階段 7:健康檢查與自我修復(Probe)

**目標**:理解 liveness / readiness probe 怎麼讓 k8s 知道 Pod 健不健康。

看 `backend/k8s/deployment.yaml` 裡的 `livenessProbe` / `readinessProbe`(都打 `/health`)。

**實驗**:把 probe 的 `path` 故意改成 `/not-exist`,重新 apply,觀察 Pod 一直 `CrashLoopBackOff` / 不進入 Ready:
```bash
kubectl apply -f backend/k8s/deployment.yaml
kubectl get pods -l app=k8s-demo-backend
kubectl describe pod <pod 名稱>   # 在 Events 看到 probe failed
```
看完記得改回 `/health`。

**驗收**:能分辨 liveness(失敗 → 重啟容器)和 readiness(失敗 → 不導流量進來,但不重啟)的差別。

---

## 階段 8:擴縮與滾動更新

**目標**:體會 k8s 的彈性。
```bash
# 手動擴到 4 個
kubectl scale deploy/k8s-demo-backend --replicas=4
kubectl get pods -l app=k8s-demo-backend

# 滾動更新:改完程式 → 重 build image → 重啟
eval $(minikube docker-env)
cd backend && docker build -t k8s-demo-backend:latest .
kubectl rollout restart deploy/k8s-demo-backend
kubectl rollout status deploy/k8s-demo-backend   # 看新舊 Pod 交替
```

**驗收**:`kubectl rollout undo deploy/k8s-demo-backend` 能回到上一版,理解這就是「可回滾的部署」。

---

## 階段 9:進階主題(挑有興趣的做)

- **ConfigMap / Secret**:把 backend 的 `PORT` 等設定從 deployment.yaml 抽到 ConfigMap。
- **Namespace**:`kubectl create ns demo`,把所有東西部署到獨立 namespace,練資源隔離。
- **Ingress**:`minikube addons enable ingress`,用一個 Ingress 同時對外暴露前端,並把 `/api` 導到後端 service——這才是正式環境串接前後端的正解(取代階段 6 的 port-forward)。
- **資源限制**:調 deployment.yaml 的 `resources.limits`,把 memory 設超低,觀察 Pod 被 OOMKilled。

---

## 收工:清理

```bash
kubectl delete -f backend/k8s/
kubectl delete -f frontend/k8s/
kubectl delete pod test-backend --ignore-not-found

minikube stop    # 保留叢集下次再用
# minikube delete  # 完全砍掉叢集
```

---

## 常用除錯指令(卡住就用)

```bash
kubectl get pods                 # 整體狀態,先看這個
kubectl describe pod <name>      # 看 Events,90% 的問題在這裡
kubectl logs <name>              # 看 app 自己的 log
kubectl logs <name> --previous   # 看上一個掛掉的容器的 log
kubectl get events --sort-by=.lastTimestamp
kubectl exec -it <name> -- sh    # 進容器裡面看
```

> 黃金準則:**Pod 沒起來先 `describe` 看 Events,app 行為怪先 `logs`。**
