# Planify Pro

Planify Pro giúp bạn quản lý công việc và lịch cá nhân trong cùng một không gian, với trợ lý AI hỗ trợ thao tác bằng tiếng Việt.

**Dùng thử:** [planify-pro-n771.onrender.com](https://planify-pro-n771.onrender.com/)

## Tính năng

- Quản lý công việc, danh sách, bước con, thời hạn và nhắc việc.
- Lịch cá nhân với sự kiện, công việc đã lên lịch và các lần lặp.
- Dashboard, tìm kiếm, bộ lọc và giao diện sáng/tối.
- Trợ lý AI hỗ trợ quản lý công việc và lịch.
- Đăng ký, đăng nhập và khôi phục tài khoản qua mã OTP email.

> Màn hình thanh toán trước khi sử dụng AI chỉ là giao diện mô phỏng; ứng dụng không thu tiền. Planify Pro hiện không đồng bộ với Google Calendar hoặc Outlook.

## Chạy local

Cần cài Docker và Docker Compose. Tại thư mục gốc repository:

```bash
cp .env.example .env
```

Mở `.env`, đặt các thông tin riêng như mật khẩu PostgreSQL/Redis và `SECRET_KEY`. Để gửi OTP, cấu hình `SMTP_EMAIL` cùng Gmail App Password trong `SMTP_PASSWORD`. Có thể thêm `AI_API_KEY` nếu muốn dùng trợ lý AI với provider đã cấu hình. Không chia sẻ hoặc commit file `.env`.

Khởi động các dịch vụ:

```bash
docker compose up -d --build
docker compose ps
```

- Ứng dụng: <http://localhost:3000>
- API và tài liệu Swagger: <http://localhost:8000/docs>
- Health check: <http://localhost:8000/health>

Backend tự chạy Alembic khi khởi động. Nếu database đã có dữ liệu, hãy sao lưu trước khi thay đổi migration; không dùng `docker compose down -v` để xử lý lỗi vì lệnh này xóa dữ liệu local.

## Công nghệ

- **Frontend:** HTML, CSS và JavaScript ES Modules; Nginx phục vụ giao diện và chuyển tiếp API.
- **Backend:** FastAPI, SQLAlchemy async, Alembic và PostgreSQL.
- **Dịch vụ:** Redis cho dữ liệu tạm; gửi email qua SMTP ở local hoặc Brevo trên Render.

## Kiểm thử

Chạy frontend tests từ thư mục gốc:

```bash
node --test frontend/tests/*.test.mjs
```

Chạy backend tests từ thư mục `backend` (sau khi cài dependencies):

```bash
python -m pytest tests -q
```

Các bài kiểm thử cần PostgreSQL phải dùng database QA riêng, không dùng database đang có dữ liệu thật.

## Tài liệu

- [Tổng quan kiến trúc, API và acceptance cases](docs/PROJECT.md)
- [Cấu hình triển khai Render](render.yaml) và image [Dockerfile.render](Dockerfile.render)
- [Ví dụ biến môi trường local](.env.example) và Render ([`.env.render.example`](.env.render.example))
