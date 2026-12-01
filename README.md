# AI Auto-Landing Page Publisher

**AI Auto-Landing Page Publisher** là nền tảng hỗ trợ tạo Landing Page bán hàng chuẩn chuyển đổi bằng trí tuệ nhân tạo (Google Gemini AI) và tự động xuất bản lên **GitHub Pages** chỉ với 1 click. Hệ thống cho phép người dùng nhập thông tin sản phẩm, chọn mẫu giao diện, sinh nội dung tiếp thị chuẩn SEO, quản lý lịch sử phiên bản và triển khai website thực tế mà không cần kiến thức lập trình.

---

## 1. Thành viên nhóm & Phân công phụ trách

| Thành viên | Mã sinh viên | Phân hệ & Vai trò đảm nhiệm |
| :--- | :--- | :--- |
| **Nguyễn Tiến Đạt** *(Nhóm trưởng)* | `B25DTCN304` | Thiết kế kiến trúc hệ thống 3 lớp, Cơ sở dữ liệu MySQL (`init_db.py`), Xác thực & bảo mật (JWT, bcrypt, chống brute-force/IDOR), Quản lý dự án (CRUD, upload ảnh, thống kê), Tích hợp Vercel & CORS. |
| **Phạm Quốc Anh** | `B25DTCN222` | Quản lý kho mẫu giao diện (`templates`), Render Engine Jinja2, Tự động nhúng thẻ Meta SEO & Open Graph, Seeding dữ liệu mẫu (`seed_templates.py`). |
| **Đinh Nguyễn Khánh Toàn** | `B25DTCN210` | Xuất bản tự động lên GitHub Pages (`deploy`), Đồng bộ trạng thái build thời gian thực (`deploy-status`), Xử lý ngoại lệ GitHub REST API. |
| **Nguyễn Vũ Thành** | `PTIT-HN-107` | Giao diện tạo chiến dịch (`campaign-new.html`), Trang chi tiết dự án (`project-detail.html`), Chuẩn hóa liên kết CTA mạng xã hội. |
| **Tuấn & Hoàng** | Thành viên nhóm | Tích hợp Google Gemini AI sinh nội dung (`generate`), Xem trước trực tiếp (`preview`), Quản lý và khôi phục lịch sử phiên bản (`project_versions`). |

---

## 2. Công nghệ sử dụng & Kiến trúc hệ thống

### 2.1. Tech Stack
- **Frontend:** HTML5, Tailwind CSS, JavaScript Vanilla (kiến trúc App Shell dùng chung `layout.js`, tự động nhận diện endpoint API qua `api.js`).
- **Backend:** Python 3.11+, FastAPI, SQLAlchemy 2.x, PyMySQL, Pydantic, Jinja2.
- **Database:** MySQL 8.0 (6 bảng: `users`, `templates`, `projects`, `project_versions`, `deployments`, `generations`).
- **Tích hợp bên thứ ba:** Google Gemini API (sinh nội dung marketing & SEO), GitHub REST API (tạo repo, đẩy mã nguồn và kích hoạt GitHub Pages).
- **Triển khai (Deployment):** Vercel (Frontend Static Hosting & Reverse Proxy), Uvicorn / Cloudflare Tunnel.

### 2.2. Luồng hoạt động tổng thể

```mermaid
flowchart LR
    U[Trình duyệt] -->|HTML/CSS/JS| FE[Frontend<br/>Vercel hoặc FastAPI Static]
    FE -->|REST API + JWT Bearer| BE[FastAPI Backend]
    BE -->|SQLAlchemy / PyMySQL| DB[(MySQL 8)]
    BE -->|Google Gemini API| AI[Gemini AI]
    BE -->|GitHub REST API| GH[GitHub Pages]
```

---

## 3. Cấu trúc thư mục dự án

```text
AI-Auto-Landing-Page-Publisher/
├── backend/
│   ├── api/                 # Các router REST API (auth, projects, templates, versions, deployments, health)
│   ├── core/                # Cấu hình môi trường (config.py), kết nối DB (database.py), bảo mật JWT (security.py)
│   ├── models/              # Các mô hình bảng SQLAlchemy
│   ├── schemas/             # Pydantic schemas kiểm tra dữ liệu đầu vào/đầu ra
│   ├── services/            # Xử lý nghiệp vụ: Gemini AI, Render Template & SEO, GitHub Deploy, CTA
│   ├── templates/           # Các mẫu giao diện HTML Jinja2 & partial thẻ SEO
│   ├── scripts/             # Script khởi tạo DB (init_db.py), nạp dữ liệu mẫu và kiểm thử tự động
│   ├── static/              # Thư mục lưu trữ ảnh sản phẩm upload
│   ├── main.py              # Điểm khởi chạy ứng dụng FastAPI, cấu hình CORS & Exception Handlers
│   └── requirements.txt     # Danh sách thư viện Python
├── frontend/
│   ├── js/                  # Logic xử lý giao diện (api.js, auth.js, layout.js, projects-page.js, ...)
│   ├── pages/               # Các trang chức năng (projects.html, campaign-new.html, project-detail.html, ...)
│   ├── index.html           # Trang Dashboard tổng quan
│   ├── login.html           # Trang đăng nhập / đăng ký
│   └── vercel.json          # Cấu hình định tuyến trên Vercel
├── docs/                    # Tài liệu đặc tả, test cases, test logs và hướng dẫn triển khai Vercel
├── vercel.json              # Cấu hình rewrite API từ Vercel về Backend
└── README.md                # Tài liệu tổng quan dự án
```

---

## 4. Các phân hệ chức năng chính

1. **Xác thực, Phân quyền & Bảo mật (`auth`):**
   - Đăng ký, đăng nhập cấp token JWT (`HS256`), băm mật khẩu bằng `bcrypt`.
   - Chống dò mật khẩu (khóa 15 phút sau 5 lần nhập sai liên tiếp, trả mã `429`), chống truy cập trái phép tài nguyên người khác (IDOR) thông qua kiểm tra quyền sở hữu ở tầng dependency.
2. **Quản lý Kho mẫu & Render SEO (`templates`):**
   - Quản lý 3 giao diện mẫu chuẩn chuyển đổi (*Modern Tech*, *Elegant Beauty*, *High-Conversion Sales*).
   - Đổ dữ liệu JSON vào template Jinja2, lọc chống XSS và tự động sinh bộ thẻ Meta SEO & Open Graph (`<title>`, `description`, `og:title`, `og:description`, `og:image`, `og:url`).
3. **Tạo chiến dịch, Sinh nội dung AI & Xem trước (`projects` & `generations`):**
   - Khởi tạo chiến dịch, upload ảnh sản phẩm an toàn (kiểm tra magic bytes, giới hạn 5 MB), chuẩn hóa các nút CTA (Zalo, Messenger, TikTok Shop, Instagram, Hotline).
   - Gọi Google Gemini AI tự động viết tiêu đề, mô tả lợi ích, đánh giá khách hàng và xem trước trực tiếp trên khung `iframe`.
4. **Quản lý phiên bản (`versions`):**
   - Tự động lưu snapshot HTML/JSON mỗi khi cập nhật nội dung, hỗ trợ xem lịch sử và khôi phục về phiên bản trước đó.
5. **Xuất bản & Đồng bộ GitHub Pages (`deployments`):**
   - Tự động tạo repository GitHub, đẩy file `index.html`, bật GitHub Pages và theo dõi trạng thái build theo thời gian thực (`Building` → `Success` / `Failed`).

---

## 5. Danh sách API tiêu biểu

| Method | Endpoint | Xác thực | Mô tả chức năng |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Không | Đăng ký tài khoản mới |
| `POST` | `/auth/login` | Không | Đăng nhập và nhận JWT Access Token |
| `GET` | `/auth/me` | Bearer | Lấy thông tin tài khoản hiện tại |
| `GET` | `/templates` | Không | Lấy danh sách mẫu giao diện Landing Page |
| `GET` | `/templates/{id}/preview` | Không | Xem trước HTML thực tế của mẫu giao diện |
| `GET` | `/projects` | Bearer | Danh sách dự án của người dùng (hỗ trợ phân trang, lọc trạng thái) |
| `GET` | `/projects/stats` | Bearer | Thống kê tổng quan Dashboard |
| `POST` | `/projects` | Bearer | Tạo chiến dịch Landing Page mới |
| `POST` | `/projects/{id}/image` | Bearer | Upload ảnh sản phẩm |
| `POST` | `/projects/{id}/generate` | Bearer | Sinh nội dung bằng Gemini AI và render HTML |
| `POST` | `/projects/{id}/preview` | Bearer | Xem trước bản render từ dữ liệu đang chỉnh sửa |
| `POST` | `/api/projects/{id}/deploy` | Bearer | Xuất bản Landing Page lên GitHub Pages |
| `GET` | `/api/projects/{id}/deploy-status` | Bearer | Kiểm tra trạng thái build GitHub Pages |

---

## 6. Hướng dẫn cài đặt & chạy hệ thống

### 6.1. Yêu cầu môi trường
- **Python:** 3.11 trở lên
- **Database:** MySQL 8.0 (XAMPP hoặc MySQL Server độc lập)
- **Trình duyệt:** Chrome, Edge hoặc Firefox bản mới nhất

### 6.2. Các bước chạy cục bộ (Local Setup)

1. **Khởi động MySQL:**
   Mở XAMPP Control Panel và nhấn **Start** ở dòng **MySQL** (cổng mặc định `3306`).

2. **Tạo môi trường ảo và cài đặt thư viện:**
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r backend/requirements.txt
   ```

3. **Cấu hình biến môi trường:**
   Tạo file `backend/.env` từ file mẫu:
   ```powershell
   Copy-Item backend/.env.example backend/.env
   ```
   Cập nhật các thông số trong `backend/.env`:
   ```env
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=
   DB_NAME=ai_landing_page_db

   GEMINI_API_KEY=your_gemini_api_key_here
   GITHUB_TOKEN=your_github_personal_access_token_here
   ```
   *(Lưu ý: `GITHUB_TOKEN` cần quyền `repo` đối với Classic Token hoặc quyền đọc/ghi **Contents**, **Pages**, **Administration** đối với Fine-grained Token).*

4. **Khởi tạo cơ sở dữ liệu và dữ liệu mẫu:**
   ```powershell
   python backend/scripts/init_db.py
   python -m backend.scripts.seed_templates
   ```

5. **Khởi chạy máy chủ Backend (FastAPI):**
   ```powershell
   cd backend
   uvicorn main:app --host 127.0.0.1 --port 8000 --reload
   ```
   - Tài liệu API tương tác (Swagger UI): `http://127.0.0.1:8000/docs`
   - Kiểm tra trạng thái hệ thống: `http://127.0.0.1:8000/api/health`

6. **Mở giao diện Web:**
   - **Chạy trực tiếp qua FastAPI:** Truy cập `http://127.0.0.1:8000/login.html`
   - **Chạy trên Vercel:** Xem hướng dẫn kết nối chi tiết tại [docs/huong_dan_deploy_vercel.md](docs/huong_dan_deploy_vercel.md) hoặc mở:
     ```text
     [https://ai-auto-landing-page-publisher-fron.vercel.app/login.html?api=http://127.0.0.1:8000](https://ai-auto-landing-page-publisher-fron.vercel.app/login.html?api=http://127.0.0.1:8000)
     ```

### 6.3. Tài khoản Demo mặc định

| Vai trò | Email | Mật khẩu | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Quản trị viên (Admin)** | `tiendat.admin@example.com` | `Admin123@` | Tài khoản quản trị mẫu |
| **Thành viên 1** | `member1@example.com` | `Password123!` | Có sẵn 3 dự án mẫu |
| **Thành viên 2** | `member2@example.com` | `Password123!` | Có sẵn 2 dự án mẫu |

---

## 7. Kiểm thử & Tài liệu QA

Hệ thống đã được kiểm thử chức năng, bảo mật và tích hợp đầy đủ trên từng phân hệ:
- **Phân hệ Quản lý Dự án & Bảo mật:** Bộ 30 test cases (API + UI) đạt tỷ lệ **30/30 PASS** — xem tại [docs/test_cases_projects_module.md](docs/test_cases_projects_module.md) và [docs/test_log_projects_module.md](docs/test_log_projects_module.md).
- **Phân hệ Quản lý Mẫu & Render SEO:** Bộ 40 test cases đạt tỷ lệ **40/40 PASS** — xem tại [docs/test_log_template_render.md](docs/test_log_template_render.md).
- **Phân hệ Xuất bản GitHub Pages:** Xem kịch bản và nhật ký kiểm thử tại `docs/testing/T02C0C3_TestCase_TestLog_DinhNguyenKhanhToan.md`.
- **Kiểm thử tự động bằng Pytest:**
  ```powershell
  pytest backend/scripts/test_seo_meta.py
  ```
