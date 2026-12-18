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
1. Đăng ký Service với:
   - `Xác minh phiên bản (CHK-RUN-04)`: `Spring Actuator (/actuator/info)`
   - `Nền tảng image yêu cầu (CHK-BLD-05)`: `linux/amd64` (hoặc `linux/amd64 + linux/arm64`)
2. Mở modal **Khởi tạo hạ tầng K8s (1-Click)**:
   - `NodePort`: `30086`, `Container Port`: `8080`, `Replicas`: `1`
   - `Initial Image`: **`nginxinc/nginx-unprivileged:alpine`** *(đã là mặc định)*
   - Bật **Khởi tạo PostgreSQL 16**, `Database Name`: `pms`, **Định dạng `DATABASE_URL`**: **`JDBC`** *(tự sinh `DATABASE_URL`, `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` khớp `DatabaseConfig` của PMS mà không cần patch tay!)*
   - Bấm nút **Preset JVM / Spring** (`CPU Limit: 1000m`, `Memory Limit: 1Gi`, `Startup Probe: 150s`)
   - Mở mục **Biến môi trường & Secret ứng dụng** → điền vào ô **Env Vars (ConfigMap)**:
     ```env
     SPRING_PROFILES_ACTIVE=prod
     APP_FRONTEND_URL=http://localhost:30087
     CORS_ALLOWED_ORIGINS=http://localhost:30087
     ```
   - Nếu package GHCR ở chế độ private: nhập GHCR username + PAT (`read:packages`)
3. Chạy lệnh `kind-proxy-30086` do hệ thống gợi ý sau khi bootstrap.

### 2.2 `pms-frontend` (`pms-frontend-staging`)
1. Đăng ký Service với:
   - `smokeEndpoints`: `/`
   - `Xác minh phiên bản (CHK-RUN-04)`: `K8s Image Digest` *(hoặc `Spring Actuator (/actuator/info)` đều tương thích)*
2. Mở modal **Khởi tạo hạ tầng K8s (1-Click)**:
   - `NodePort`: `30087`, `Container Port`: `8080`, `Replicas`: `1`
   - `Initial Image`: **`nginxinc/nginx-unprivileged:alpine`**
   - **Tắt** Khởi tạo PostgreSQL 16
   - Nhập GHCR username + PAT nếu package private
3. Chạy lệnh `kind-proxy-30087` do hệ thống gợi ý.
4. Không cần patch env cho Staging (image mặc định đã trỏ `BACKEND_UPSTREAM=http://pms-backend.pms-backend-staging.svc.cluster.local:8080`). Khi lên Production, thêm Env Var `BACKEND_UPSTREAM=http://pms-backend.pms-backend-prod.svc.cluster.local:8080` ngay trong modal Bootstrap.

## 3. Cấu hình tích hợp bên thứ 3

| Tích hợp | Biến môi trường | Ghi chú |
|---|---|---|
| Link frontend trong email | `APP_FRONTEND_URL` (BE) | **Bắt buộc set** theo môi trường (vd `http://localhost:30087`) để không dẫn về Vercel của nhóm |
| CORS | `CORS_ALLOWED_ORIGINS` (BE) | Set cùng URL frontend (vd `http://localhost:30087`) |
| Google OAuth | `GOOGLE_CLIENT_ID` (BE), `VITE_GOOGLE_CLIENT_ID` (FE build-arg) | Đang dùng Client ID `119886084814-6eqjf3tlt829naldgh0af1guapq7jh9j.apps.googleusercontent.com` (đã mở `http://pms-fe.13.236.94.205.nip.io`). Nếu test Google Login trên Staging, thêm `http://localhost:30086` vào **Authorized JavaScript origins** trên Google Cloud Console |
| Brevo / Resend / SMTP | `BREVO_API_KEY`, `RESEND_API_KEY`, `SPRING_MAIL_*` | Tùy chọn — đưa qua K8s Secret nếu muốn gửi email thật |
| MinIO / đính kèm | `MINIO_URL` | Mặc định `http://localhost:9000` → tự fallback lưu PostgreSQL + `/app/uploads/attachments` |
