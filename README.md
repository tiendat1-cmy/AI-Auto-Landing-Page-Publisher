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

### 1. Chức năng chính & cấu trúc mã nguồn phụ trách

| Nhóm chức năng | Nội dung đảm nhiệm | Mã nguồn chính |
| :--- | :--- | :--- |
| **Kiến trúc hệ thống** | Thiết kế kiến trúc 3 lớp Frontend – Backend – Database; cấu hình CORS, xử lý lỗi tập trung, phục vụ static frontend và tương thích Vercel Reverse Proxy. | `backend/main.py`, `backend/core/config.py`, `backend/core/database.py`, `vercel.json` |
| **Xác thực & phân quyền** | Đăng ký/đăng nhập, băm mật khẩu bcrypt, cấp JWT, dependency xác thực, kiểm tra quyền sở hữu, chống brute-force và chống IDOR. | `backend/api/auth.py`, `backend/core/security.py`, `backend/schemas/auth.py`, `frontend/login.html`, `frontend/js/auth.js`, `frontend/js/api.js` |
| **Quản lý dự án** | CRUD landing page, phân trang/lọc trạng thái, thống kê Dashboard, upload ảnh, xem trước, xóa mềm và đồng bộ trạng thái xuất bản. | `backend/api/projects.py`, `backend/schemas/project.py`, `frontend/pages/projects.html`, `frontend/pages/campaign-new.html`, `frontend/pages/project-detail.html`, `frontend/js/projects-page.js` |
| **Cơ sở dữ liệu & khởi tạo** | Thiết kế các bảng `users`, `projects`, `project_versions`, `deployments`, `generations`; script tạo database, bổ sung cột và seed dữ liệu mẫu. | `backend/scripts/init_db.py`, `backend/models/*.py` |
| **Kiểm thử & tài liệu** | Bộ 30 test case API + UI cho module dự án, nhật ký kiểm thử, báo cáo lỗi và đánh giá bảo mật. | `docs/test_cases_projects_module.md`, `docs/test_log_projects_module.md` |

### 2. Kiến trúc hệ thống & luồng xử lý

#### 2.1. Sơ đồ tổng thể

```mermaid
flowchart LR
    U[Trình duyệt] -->|HTML/CSS/JS| FE[Frontend<br/>Vercel hoặc FastAPI Static]
    FE -->|REST API + JWT Bearer| BE[FastAPI Backend]
    BE -->|SQLAlchemy / PyMySQL| DB[(MySQL 8)]
    BE -->|Google Gemini API| AI[Gemini AI]
    BE -->|GitHub REST API| GH[GitHub Pages]