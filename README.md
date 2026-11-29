# AI Auto-Landing Page Publisher

Hệ thống AI tự động tạo nội dung bán hàng chuẩn chuyển đổi và xuất bản Landing Page lên GitHub Pages chỉ với 1 click.

## Cấu Trúc Dự Án
- `frontend/`: Giao diện Web quản lý (HTML, Tailwind CSS, JavaScript Vanilla, App Shell).
- `backend/`: Máy chủ API xây dựng bằng FastAPI, tích hợp Google Gemini AI, MySQL và GitHub API.
- `docs/`: Tài liệu đặc tả, kiểm thử và hướng dẫn triển khai.

## Demo Trực Tuyến Trên Vercel
- **Tài liệu hướng dẫn triển khai & kiểm thử**: Xem chi tiết tại [docs/huong_dan_deploy_vercel.md](docs/huong_dan_deploy_vercel.md).
- **Cấu hình Vercel**: Đã có sẵn file cấu hình `vercel.json` ở thư mục gốc và `frontend/vercel.json`.
- **Tài khoản Demo mẫu**:
  - `tiendat.admin@example.com` / `Admin123@`
  - `member1@example.com` / `Password123!`
## Phân hệ Kiến trúc Hệ thống, Xác thực & Quản lý Dự án (Nguyễn Tiến Đạt - B25DTCN304)

### 1. Hướng dẫn cài đặt & chạy cục bộ (Local Setup)

#### Yêu cầu môi trường
- Python 3.11+
- MySQL 8.0 (XAMPP hoặc MySQL Server độc lập)
- Cloudflare Tunnel (`cloudflared`) nếu kết nối với Frontend trên Vercel

#### Các bước khởi chạy Backend
1. **Khởi động MySQL** (mở XAMPP Control Panel $\rightarrow$ Start **MySQL** trên cổng `3306`) và tạo database `ai_landing_page_db`.
2. **Kích hoạt môi trường ảo và cài đặt thư viện:**
   ```bash
   python -m venv venv
   # Windows PowerShell:
   .\venv\Scripts\Activate.ps1
   pip install -r backend/requirements.txt



   
## Phân hệ Quản lý Mẫu Giao diện (Templates), Render HTML & Tự động hóa SEO (Phạm Quốc Anh - B25DTCN222)

### 1. Chức năng chính & Cấu trúc mã nguồn phụ trách
- **Quản lý kho mẫu giao diện (Template Registry):** Thiết kế bảng `templates` trong MySQL (`backend/models/template.py`, `backend/schemas/template.py`) lưu trữ tên, mô tả, ảnh thumbnail, đường dẫn file HTML và danh sách biến động `placeholders` (JSON) làm cầu nối giữa dữ liệu AI sinh ra và giao diện vật lý.
- **Khởi tạo dữ liệu mẫu (Database Seeding):** Nạp sẵn 3 mẫu Landing Page mặc định (*Modern Tech*, *Elegant Beauty*, *High-Conversion Sales*) qua script `backend/scripts/seed_templates.py` theo cơ chế chống trùng lặp (idempotent).
- **API Quản lý & Xem trước Template (`backend/routers/templates.py`):**
  - `GET /templates`: Lấy danh sách toàn bộ mẫu giao diện khả dụng.
  - `GET /templates/{id}`: Lấy thông tin chi tiết và danh sách `placeholders` của mẫu.
  - `GET /templates/{id}/preview`: Render trực tiếp mã nguồn HTML thực tế phục vụ khung xem trước (`iframe` sandbox an toàn với `X-Frame-Options: SAMEORIGIN`).
- **Render Engine & Tự động điền thẻ SEO (`backend/services/template_service.py`):**
  - Đổ dữ liệu JSON từ Gemini AI vào các template Jinja2 (`backend/templates/*.html`), tự động xử lý giá trị mặc định, fallback khi thiếu dữ liệu và lọc an toàn chống XSS.
  - Tự động sinh và nhúng bộ thẻ Meta SEO & Open Graph (`<title>`, `description`, `og:title`, `og:description`, `og:image`, `og:url`) thông qua `backend/templates/partials/seo_meta.html`.
- **Kiểm thử & Tài liệu QA (`docs/`):** Xây dựng bộ 40 test cases và nhật ký xác minh kiểm thử (`docs/test_cases_template_render.md`, `docs/test_cases_template_render.csv`, `docs/test_log_template_render.md`) đạt tỷ lệ Pass 100%.

### 2. Hướng dẫn nạp dữ liệu mẫu & kiểm thử phân hệ

#### Khởi tạo 3 mẫu Landing Page mặc định (Seed Data)
Sau khi khởi động MySQL và kích hoạt môi trường ảo `venv`, chạy lệnh sau tại thư mục gốc dự án để nạp 3 mẫu giao diện vào bảng `templates`:
```powershell
python -m backend.scripts.seed_templates
```

#### Kiểm tra API & Xem trước giao diện
1. Khởi chạy máy chủ FastAPI:
   ```powershell
   uvicorn backend.main:app --reload
   ```
2. Truy cập Swagger UI tại `http://127.0.0.1:8000/docs` hoặc kiểm tra trực tiếp các endpoint:
   - Danh sách template: `GET http://127.0.0.1:8000/templates`
   - Xem trước HTML mẫu số 1: `GET http://127.0.0.1:8000/templates/1/preview`

#### Chạy kiểm thử tự động (Verification Tests)
```powershell
pytest backend/scripts/test_seo_meta.py
```
*(Chi tiết 40 kịch bản kiểm thử và nhật ký xác minh sau sửa lỗi xem tại [docs/test_log_template_render.md](docs/test_log_template_render.md)).*
