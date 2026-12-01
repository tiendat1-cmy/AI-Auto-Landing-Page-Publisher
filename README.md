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

---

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