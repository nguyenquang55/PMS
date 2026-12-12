# Triển khai PMS qua Release Orchestrator

Tài liệu cấu hình 2 dịch vụ monorepo (`pms-backend` và `pms-frontend`) trên Release Orchestrator cho cụm Kind cục bộ (`https://127.0.0.1:10280`) và bảng cấu hình endpoint bên thứ 3.

## 1. Đăng ký 2 Service trên Release Orchestrator

| Trường | `pms-backend` | `pms-frontend` |
|---|---|---|
| Repository | `nguyenquang55/PMS` | `nguyenquang55/PMS` |
| `rootDir` | `backend` | `frontend` |
| `deploymentName` / `containerName` | `pms-backend` / `pms-backend` | `pms-frontend` / `pms-frontend` |
| `ciWorkflowFile` | `release-pipeline.yml` | `release-pipeline.yml` |
| `protectedBranch` | `main` | `main` |
| `onlineImageRepository` | `ghcr.io/nguyenquang55/pms-backend` | `ghcr.io/nguyenquang55/pms-frontend` |
| `smokeEndpoints` | `/api/health` | `/` *(bắt buộc, không dùng mặc định `/actuator/health`)* |
| Staging endpoint | `https://127.0.0.1:10280` | `https://127.0.0.1:10280` |
| Staging namespace | `pms-backend-staging` | `pms-frontend-staging` |
| `healthCheckPath` | `/api/health` | `/` |
| `appBaseUrl` | `http://localhost:30086` | `http://localhost:30087` |

## 2. Bootstrap hạ tầng K8s (Kind cục bộ)

### 2.1 `pms-backend` (`pms-backend-staging`)
1. Mở modal **Khởi tạo hạ tầng K8s**:
   - `NodePort`: `30086`, `Container Port`: `8080`, `Replicas`: `1`
   - `Initial Image`: **`nginxinc/nginx-unprivileged:alpine`** *(không dùng `nginx:alpine` vì chạy `root` sẽ lỗi `CreateContainerConfigError`)*
   - Bật **Khởi tạo PostgreSQL 16**, `Database Name`: `pms`
   - Nếu package GHCR ở chế độ private: nhập GHCR username + PAT (`read:packages`)
2. Chạy lệnh `kind-proxy-30086` do hệ thống gợi ý sau khi bootstrap.
3. Patch Secret & Deployment để khớp `DatabaseConfig` của PMS (ưu tiên `DATABASE_URL`, không dùng chuỗi Npgsql `Host=postgres;...` và tắt TLS cho Postgres nội bộ) và tăng thời gian khởi động cho Flyway:

```powershell
# 1) Đọc mật khẩu Postgres đã sinh
$pwd = docker exec devops-control-plane kubectl --kubeconfig=/etc/kubernetes/admin.conf `
  -n pms-backend-staging get secret pms-backend-db-secret -o jsonpath='{.data.POSTGRES_PASSWORD}'
$plainPwd = [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($pwd))

# 2) Patch DATABASE_URL sang định dạng postgresql://...?sslmode=disable
$patchJson = "{""stringData"":{""DATABASE_URL"":""postgresql://appuser:${plainPwd}@postgres:5432/pms?sslmode=disable""}}"
docker exec devops-control-plane kubectl --kubeconfig=/etc/kubernetes/admin.conf `
  -n pms-backend-staging patch secret pms-backend-db-secret --type merge -p $patchJson

# 3) Thiết lập biến môi trường runtime (link email + CORS trỏ về staging FE, không trỏ Vercel nhóm)
docker exec devops-control-plane kubectl --kubeconfig=/etc/kubernetes/admin.conf `
  -n pms-backend-staging set env deployment/pms-backend `
  SPRING_PROFILES_ACTIVE=prod `
  APP_FRONTEND_URL=http://localhost:30087 `
  CORS_ALLOWED_ORIGINS=http://localhost:30087

# 4) Tăng RAM limit (1Gi) và thêm startupProbe chờ tối đa 180s cho 23 migration Flyway
$deployPatch = '{"spec":{"template":{"spec":{"containers":[{"name":"pms-backend","resources":{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"1000m","memory":"1Gi"}},"startupProbe":{"httpGet":{"path":"/api/health","port":8080},"periodSeconds":5,"failureThreshold":36}}]}}}}'
docker exec devops-control-plane kubectl --kubeconfig=/etc/kubernetes/admin.conf `
  -n pms-backend-staging patch deployment pms-backend --type strategic -p $deployPatch
```

### 2.2 `pms-frontend` (`pms-frontend-staging`)
1. Mở modal **Khởi tạo hạ tầng K8s**:
   - `NodePort`: `30087`, `Container Port`: `8080`, `Replicas`: `1`
   - `Initial Image`: **`nginxinc/nginx-unprivileged:alpine`**
   - **Tắt** Khởi tạo PostgreSQL 16
   - Nhập GHCR username + PAT nếu package private
2. Chạy lệnh `kind-proxy-30087` do hệ thống gợi ý.
3. Không cần patch env cho Staging (image mặc định đã trỏ `BACKEND_UPSTREAM=http://pms-backend.pms-backend-staging.svc.cluster.local:8080`). Khi lên Production, đổi upstream bằng:

```bash
kubectl -n pms-frontend-prod set env deployment/pms-frontend \
  BACKEND_UPSTREAM=http://pms-backend.pms-backend-prod.svc.cluster.local:8080
```

## 3. Cấu hình tích hợp bên thứ 3

| Tích hợp | Biến môi trường | Ghi chú |
|---|---|---|
| Link frontend trong email | `APP_FRONTEND_URL` (BE) | **Bắt buộc set** theo môi trường (vd `http://localhost:30087`) để không dẫn về Vercel của nhóm |
| CORS | `CORS_ALLOWED_ORIGINS` (BE) | Set cùng URL frontend (vd `http://localhost:30087`) |
| Google OAuth | `GOOGLE_CLIENT_ID` (BE), `VITE_GOOGLE_CLIENT_ID` (FE build-arg) | Đang dùng client ID của nhóm (`337423940351-r77410qsu9b5mf8m8ldsie3cprn8ks6b.apps.googleusercontent.com`). Cần nhờ chủ Google Cloud Console của nhóm thêm `http://localhost:30087` vào **Authorized JavaScript origins** |
| Brevo / Resend / SMTP | `BREVO_API_KEY`, `RESEND_API_KEY`, `SPRING_MAIL_*` | Tùy chọn — đưa qua K8s Secret nếu muốn gửi email thật |
| MinIO / đính kèm | `MINIO_URL` | Mặc định `http://localhost:9000` → tự fallback lưu PostgreSQL + `/app/uploads/attachments` |
