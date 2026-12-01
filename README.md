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

## 🚀 Tính năng Xuất bản & Đồng bộ GitHub Pages (Sprint 3)

- **Phụ trách triển khai & kiểm thử:** Đinh Nguyễn Khánh Toàn (`B25DTCN210`)
- **Các chức năng chính đã hoàn thiện:**
  1. **Tự động xuất bản lên GitHub Pages (`POST /api/projects/{project_id}/deploy`):** Render mã nguồn HTML từ phiên bản mới nhất (`project_versions`) hoặc file template gốc (`templates`), tự động tạo repository, đẩy `index.html`, bật GitHub Pages và chờ build xong trước khi cập nhật trạng thái `Success`.
  2. **Đồng bộ trạng thái Build thời gian thực (`GET /api/projects/{project_id}/deploy-status`):** Truy vấn API GitHub Pages để cập nhật trạng thái (`Building`, `Success`, `Failed`) và chỉ mở khóa đường dẫn `github_pages_url` khi `is_built = true`.
  3. **Xử lý ngoại lệ GitHub API:** Tự động thử lại ngắn hạn khi gặp Rate Limit (`429`), tự động đổi tên khi trùng repository (`422`/`409`), và phân tách lỗi token GitHub (`503` kèm header `X-GitHub-Error: auth`) để hiển thị cảnh báo thân thiện.
  4. **Giao diện quản lý trạng thái & Truy cập Website:** Hiển thị badge trạng thái, nút **Truy cập website** và nút **Copy link** trên `index.html`, `projects.html`, `deploy.html`.
  5. **Tài liệu kiểm thử:** Lưu tại `docs/testing/T02C0C3_TestCase_TestLog_DinhNguyenKhanhToan.md`.