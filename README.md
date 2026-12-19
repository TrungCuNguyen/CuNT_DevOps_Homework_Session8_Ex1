# QuickBite — Self-hosted GitHub Actions Runner (Docker Socket Mount)

## 1. Phân tích lỗi

Khi luồng CI trên Self-hosted Runner chạy trong container gặp lỗi:

```text
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
```

**Nguyên nhân:**
- Docker CLI bên trong container Runner mặc định gửi lệnh tới Docker daemon qua Unix socket `/var/run/docker.sock`.
- Container là môi trường cô lập (isolated); mặc định nó **không** có tiến trình `dockerd` riêng đang chạy bên trong và cũng **không** nhìn thấy file `/var/run/docker.sock` của máy chủ host.
- Do đó, khi job CI gọi `docker info` hoặc `docker build`, Docker CLI không tìm thấy socket lắng nghe nên báo lỗi không thể kết nối tới Docker daemon.

## 2. Giải pháp (Docker-out-of-Docker / DooD)

Mount trực tiếp Unix socket `/var/run/docker.sock` từ máy chủ Linux host vào bên trong container Runner trong file [`docker-compose.yml`](./docker-compose.yml):

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
  - /tmp/runner/work:/tmp/runner/work
```

- `/var/run/docker.sock:/var/run/docker.sock`: Cho phép Docker CLI trong container Runner giao tiếp trực tiếp với Docker daemon đang chạy trên máy host.
- `/tmp/runner/work:/tmp/runner/work`: Đồng bộ thư mục làm việc giữa container và host để khi chạy `docker build` hoặc bind-mount trong CI không bị lệch đường dẫn.

## 3. Hướng dẫn triển khai và kiểm chứng trên máy chủ Linux

### Bước 1: Cấu hình biến môi trường

```bash
cp .env.example .env
```

Mở `.env` và điền `REPO_URL` cùng `ACCESS_TOKEN` (PAT của GitHub có quyền `repo`).

### Bước 2: Khởi động lại Runner

```bash
docker compose down
docker compose up -d
docker compose logs -f github-runner
```

> **Lưu ý quyền truy cập socket trên Linux:** Nếu log báo `permission denied while trying to connect to the Docker daemon socket`, kiểm tra GID của socket trên host:
> ```bash
> stat -c '%g' /var/run/docker.sock
> ```
> Sau đó mở comment mục `group_add` trong `docker-compose.yml` và điền GID vừa lấy được, rồi chạy lại `docker compose up -d`.

### Bước 3: Kiểm chứng trên GitHub Actions

1. Push code lên nhánh `main` (hoặc chạy thủ công workflow `QuickBite Docker CI` qua `workflow_dispatch`).
2. Workflow [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) sẽ chạy trên `self-hosted`, thực thi `docker info` và `docker build -t quickbite-app:${{ github.sha }} .` dựa trên [`Dockerfile`](./Dockerfile).
3. Kiểm tra tab **Actions** trên GitHub để xác nhận các bước chạy thành công và chụp màn hình log nộp bài.
