# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Hoàng Minh Nhật
Mã sinh viên: N24DTCN060
Lớp: HCM-KS24-CNTT1
Repository: https://github.com/MinhNhat161006/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc_03

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Chạy `docker compose -f junior/docker-compose.yml up -d --build` báo lỗi không tìm thấy thư mục `junior/app` (xem trực tiếp output terminal). | Tệp `docker-compose.yml` nằm trong thư mục `junior/` nhưng `api` khai báo `build: ./app` nên Compose tìm sai đường dẫn. | Sửa `build: ./app` thành `build: ../app` trong `junior/docker-compose.yml`. | `docker compose -f junior/docker-compose.yml build api` build thành công. |
| 2 | Container `api` không kết nối được CSDL, log `docker compose -f junior/docker-compose.yml logs api` báo không phân giải được host `postgres` (`UnknownHostException`). | `postgres` chỉ gắn vào network `data`, còn `api` chỉ gắn vào network `backend` nên hai container bị tách mạng không giao tiếp được. | Gắn thêm network `data` cho dịch vụ `api` (dịch vụ `api` nối giữa `data` và `backend`, giữ nguyên tách biệt `gateway` không chạm trực tiếp `data`). | `docker compose -f junior/docker-compose.yml logs api` không còn lỗi `UnknownHostException`. |
| 3 | Container `api` vẫn báo `Connection refused` tới `postgres:5433` trong `docker compose -f junior/docker-compose.yml logs api`. | Trong `junior/docker-compose.yml`, biến `DB_PORT` của `api` bị đặt là `"5433"`, trong khi PostgreSQL bên trong container chạy cổng mặc định `5432`. | Sửa `DB_PORT: "5433"` thành `DB_PORT: "5432"`. | `docker compose -f junior/docker-compose.yml ps` thấy `api` lên trạng thái `healthy`. |
| 4 | Gọi `curl -i http://localhost:8090/api/products` báo lỗi kết nối bị đóng (`Empty reply from server` / `Connection reset`). | Trong `junior/nginx/default.conf`, Nginx lắng nghe ở cổng `80` (`listen 80;`), nhưng `gateway` trong `junior/docker-compose.yml` lại ánh xạ `ports: "8090:8080"`. | Sửa `ports` của `gateway` thành `"8090:80"`, đồng thời chỉ để `gateway` mở cổng ra máy. | `curl -i http://localhost:8090/api/products` trả `200 OK`; `curl -i http://localhost:8090/actuator/health` có `"status":"UP"` và `"db":{"status":"UP"}`. |
| 5 | Khởi động lần đầu trên volume trống (`down -v` rồi `up -d`), `api` chạy trước khi `postgres` kịp khởi tạo xong nên gặp lỗi kết nối DB ban đầu và thiếu trạng thái `healthy`. | `depends_on: - postgres` chỉ chờ container tạo xong chứ chưa chờ DB sẵn sàng; chưa cấu hình `healthcheck`, chính sách `restart` và giới hạn bộ nhớ cho `api`. | Thêm `healthcheck` (`pg_isready` cho `postgres`, `wget` `/actuator/health` cho `api`), đặt `depends_on` dùng `condition: service_healthy`, thêm `restart: unless-stopped` cho cả 3 dịch vụ và `mem_limit: 512m` cho `api`. | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build`, sau đó kiểm tra `docker compose -f junior/docker-compose.yml ps` (cả 2 `healthy`) và `docker inspect` thấy `RestartCount=0`, `Memory=536870912`. |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai tên runner (`runs-on: ubuntu-lastest`):** Gõ sai chính tả khiến job không tìm thấy máy chạy → sửa thành `ubuntu-latest`.
2. **Thiếu quyền đẩy package lên GHCR:** `GITHUB_TOKEN` mặc định chỉ có quyền đọc nên đẩy image sẽ bị lỗi `403 / permission_denied` → bổ sung `permissions: contents: read` và `packages: write`.
3. **Bước Test sai thư mục làm việc:** Lệnh `./gradlew test` chạy ở thư mục gốc repository trong khi `gradlew` nằm ở `app/` → tách thành job `test` với `working-directory: app`, bật `cache: gradle`, cấp quyền `chmod +x gradlew`, và cho job `image` phụ thuộc `needs: test` để chỉ đẩy image khi test xanh.
4. **Sai địa chỉ registry đăng nhập (`ghcr.com`):** Địa chỉ đúng của GitHub Container Registry là `ghcr.io` → sửa `registry: ghcr.io`.
5. **Sai đường dẫn Dockerfile (`file: Dockerfile`):** Tệp Dockerfile nằm trong `app/` → sửa thành `file: ./app/Dockerfile` (cùng `context: ./app` và thêm `docker/setup-buildx-action@v3`).
6. **Tên tài khoản trong tag image có chữ hoa (`MinhNhat161006`):** GHCR yêu cầu tên repository/owner trong tag phải hoàn toàn viết thường → thêm bước dùng `tr '[:upper:]' '[:lower:]'` chuẩn hóa thành `ghcr.io/minhnhat161006/shoplite-api`, gắn đồng thời 2 tag `:${{ github.ref_name }}` và `:latest`, đồng thời truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `/api/version` trả đúng tên tag.

- **Kiểm chứng:** Push tag `deploy-1` trên `main`, tab Actions chạy xanh cả job `test` và `image`; mở Public cho package `shoplite-api`; chạy `docker run --rm -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/minhnhat161006/shoplite-api:deploy-1` và gọi `curl http://localhost:8080/actuator/health` (trả `UP`) cùng `curl http://localhost:8080/api/version` (trả `{"version":"deploy-1"}`).

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Giải thích vì sao `api` không gọi được `postgres` trong `junior/docker-compose.yml` và cách cấu hình `healthcheck` cho `postgres:16-alpine` cùng Spring Boot trên Alpine. | Gợi ý đưa cả 3 dịch vụ `gateway`, `api`, `postgres` vào chung một network duy nhất và dùng `curl` để kiểm tra `/actuator/health` trong healthcheck của `api`. | **Sửa:** Giữ nguyên kiến trúc 2 network `data` và `backend` sẵn có, chỉ cho `api` tham gia cả 2 network để `gateway` vẫn không truy cập trực tiếp được `postgres`; đồng thời bỏ `curl` vì image `eclipse-temurin:17-jre-alpine` không cài sẵn `curl`, đổi sang dùng `wget -qO-` có sẵn trong Alpine. Đã kiểm chứng `docker compose -f junior/docker-compose.yml ps` báo cả `postgres` và `api` đều `(healthy)` và `RestartCount=0`. |
| 2 | Cách sửa lỗi đẩy image lên GitHub Container Registry trong `.github/workflows/release.yml` khi tên tài khoản có chữ in hoa và truyền phiên bản từ tag Git vào image. | Gợi ý thêm `permissions: packages: write`, sửa `ghcr.com` thành `ghcr.io`, chuyển `github.repository_owner` sang chữ thường bằng `tr`, dùng `build-args: APP_VERSION=${{ github.ref_name }}` và tách job `test` bằng `needs: test`. | **Giữ:** Đúng chuẩn GitHub Actions, tránh lỗi viết hoa tên repo của Docker/GHCR và đảm bảo chỉ push image khi unit test đã xanh. Đã kiểm chứng bằng cách đẩy tag `deploy-1`, pipeline xanh, bật Public rồi chạy container và gọi `GET /api/version` trả về `{"version":"deploy-1"}`. |
| 3 | Cách đặt tên biến môi trường trong `junior/docker-compose.yml` để đọc từ tệp `.env`. | Gợi ý dùng 3 biến `${PG_DB}`, `${PG_USER}`, `${PG_PASSWORD}` giống tệp `docker-compose.yml` ở thư mục gốc. | **Bỏ:** Kiểm tra lại `junior/.env.example` của đề thấy chỉ khai báo duy nhất khóa `DB_PASSWORD`, tên DB và user cố định là `shoplite`. Nếu đổi tên biến thì khi bộ chấm nạp tệp `.env` riêng sẽ lỗi mật khẩu rỗng, nên giữ đúng `${DB_PASSWORD}` theo `junior/.env.example`. Đã kiểm chứng chạy `cp junior/.env.example junior/.env` và `docker compose -f junior/docker-compose.yml up -d --build` thành công. |
