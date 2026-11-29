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
```

#### 2.2. Các lớp chính

- **Frontend (`frontend/`)**: HTML + Tailwind CSS (CDN) + JavaScript Vanilla. App Shell dùng chung (`js/layout.js`), API client (`js/api.js`) tự gắn token và tự phát hiện backend khi chạy local hoặc trên Vercel.
- **Backend (`backend/`)**: FastAPI chia router theo miền nghiệp vụ (`auth`, `projects`, `templates`, `versions`, `deployments`, `health`); Pydantic validate dữ liệu đầu vào; tầng service xử lý render HTML, Gemini và GitHub.
- **Database**: MySQL 8, truy cập qua SQLAlchemy 2.x (phần lớn API) và PyMySQL (auth) nhưng dùng chung cấu hình trong `core/config.py`.
- **Tích hợp ngoài**: Gemini sinh nội dung; GitHub API tạo repository, push code và bật GitHub Pages.
- **Triển khai**: Frontend tĩnh trên Vercel; `vercel.json` rewrite các nhánh `/auth`, `/projects`, `/api`, `/templates`, `/deployments`, `/versions`, `/static` sang backend; CORS cho phép các domain `*.vercel.app`.

#### 2.3. Mô hình dữ liệu cốt lõi

| Bảng | Vai trò | Quan hệ chính |
| :--- | :--- | :--- |
| `users` | Tài khoản người dùng, mật khẩu đã băm | 1-n `projects` |
| `projects` | Chiến dịch/landing page, trạng thái, repo, link GitHub Pages, xóa mềm | n-1 `users`, n-1 `templates`; 1-n `project_versions`, `deployments`, `generations` |
| `project_versions` | Snapshot HTML/JSON theo từng lần cập nhật | n-1 `projects` |
| `deployments` | Lịch sử xuất bản GitHub Pages | n-1 `projects` |
| `generations` | Lịch sử sinh nội dung bằng Gemini | n-1 `projects` |
| `templates` | Kho giao diện mẫu | 1-n `projects` |

### 3. Xác thực, phân quyền & bảo mật

#### 3.1. API xác thực

| Method | Endpoint | Xác thực | Mô tả |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Không | Đăng ký tài khoản mới; `full_name` 2–100 ký tự, email hợp lệ và chưa tồn tại, mật khẩu tối thiểu 8 ký tự. Trả `201` khi thành công, `409` nếu email đã được sử dụng. |
| `POST` | `/auth/login` | Không | Kiểm tra email/mật khẩu, trả JWT access token. Sai thông tin trả `401` kèm số lần thử còn lại; sai 5 lần liên tiếp trả `429` và khóa 15 phút. |
| `GET` | `/auth/me` | Bearer | Lấy thông tin người dùng đang đăng nhập (`id`, `full_name`, `email`, `created_at`). |

#### 3.2. Luồng đăng nhập & gọi API bảo vệ

1. Người dùng đăng nhập tại `login.html` → gọi `POST /auth/login`.
2. Backend đối chiếu email, xác thực mật khẩu bằng bcrypt và ký JWT HS256 với payload `sub`, `email`, `exp` (thời hạn mặc định 60 phút).
3. Frontend lưu token vào `localStorage` (khóa `lp_access_token`); mọi request đi qua `apiRequest()` đều tự gắn header `Authorization: Bearer <token>`.
4. Backend giải mã token trong dependency `get_current_user`, sau đó truy vấn lại người dùng trong database. Token thiếu/sai/hết hạn trả `401` với mã `INVALID_TOKEN` hoặc `TOKEN_EXPIRED`.
5. Với các API thao tác trên một dự án, dependency `get_owned_project` kiểm tra thêm quyền sở hữu: dự án không tồn tại hoặc đã xóa mềm → `404`; dự án thuộc người khác → `403`.
6. Khi nhận `401`, frontend tự xóa token và chuyển về `login.html`; đăng xuất thủ công cũng xóa token khỏi trình duyệt.

#### 3.3. Cơ chế bảo mật đã triển khai

- **Băm mật khẩu**: bcrypt với salt ngẫu nhiên; cắt 72 byte theo giới hạn của bcrypt để tương thích ổn định với bcrypt 4.x/passlib.
- **Chống brute-force**: theo dõi số lần đăng nhập sai theo email và theo cặp IP + email; sai 5 lần liên tiếp sẽ khóa 15 phút, trả `429 TOO_MANY_LOGIN_ATTEMPTS` kèm số phút còn lại. Bộ đếm đặt trong bộ nhớ, phù hợp môi trường demo một tiến trình; khi chạy production nên chuyển sang Redis.
- **Chống IDOR**: `user_id` của dự án luôn lấy từ JWT ở phía server, bỏ qua `user_id` do client gửi lên; mọi endpoint `/projects/{id}` dùng chung `get_owned_project`.
- **CORS & lỗi tập trung**: whitelist origin local + regex `https://.*\.vercel\.app`; exception handler chuẩn hóa JSON lỗi và che API key/token (`***HIDDEN***`) trước khi trả về.
- **Upload an toàn**: giới hạn 5 MB, chỉ nhận JPG/PNG/WebP, kiểm tra magic bytes, đọc theo chunk 64 KB, đặt tên file bằng UUID và xóa ảnh cũ khi thay ảnh mới.
- **Xóa mềm**: dự án bị xóa chỉ đánh dấu `deleted_at` và `status = 'deleted'`, không xóa cứng, bảo toàn lịch sử phiên bản và deployment.

### 4. Module Quản lý Dự án (Projects)

#### 4.1. Danh sách API

| Method | Endpoint | Quyền | Chức năng |
| :--- | :--- | :--- | :--- |
| `GET` | `/projects` | Bearer | Danh sách dự án của người dùng; hỗ trợ `page`, `page_size` (1–100, mặc định 10) và `status`. |
| `GET` | `/projects/stats` | Bearer | Thống kê Dashboard: tổng dự án, nháp, đang deploy, đã xuất bản, lỗi, lượt sinh nội dung, lượt deploy và 5 dự án gần nhất. |
| `POST` | `/projects` | Bearer | Tạo dự án mới ở trạng thái `draft`; `user_id` lấy từ JWT. |
| `GET` | `/projects/{id}` | Chủ sở hữu | Xem chi tiết dự án. |
| `PUT` / `PATCH` | `/projects/{id}` | Chủ sở hữu | Cập nhật dữ liệu, render lại HTML, push GitHub và tạo snapshot phiên bản. |
| `DELETE` | `/projects/{id}` | Chủ sở hữu | Xóa mềm dự án và xóa repository GitHub nếu có. |
| `POST` | `/projects/{id}/image` | Chủ sở hữu | Upload ảnh sản phẩm (`multipart/form-data`, trường `file`). |
| `POST` | `/projects/{id}/preview` | Chủ sở hữu | Render bản xem trước từ dữ liệu đang chỉnh sửa, không lưu database. |
| `POST` | `/projects/{id}/generate` | Chủ sở hữu | Sinh nội dung bằng Gemini và render file `index.html`. |
| `POST` | `/projects/{id}/deploy` | Chủ sở hữu | Xuất bản landing page lên GitHub Pages. |
| `GET` | `/projects/{id}/deploy-status` | Chủ sở hữu | Kiểm tra trạng thái build GitHub Pages và đồng bộ lại database. |

> Các router dự án được gắn ở cả hai tiền tố `/projects` và `/api/v1/projects` để tương thích với frontend và các nhánh tích hợp cũ.

#### 4.2. Quy tắc nghiệp vụ & validate

- `campaign_name`, `product_name`: bắt buộc, 1–255 ký tự, tự động trim và chặn chuỗi chỉ gồm khoảng trắng.
- `product_description`: tối đa 5000 ký tự; `price` phải lớn hơn hoặc bằng 0; `color_theme` đúng định dạng hex `#RRGGBB`.
- `image_url`, `repo_url`, `github_pages_url`: bắt buộc bắt đầu bằng `http://` hoặc `https://`; các trường `facebook_url`, `tiktok_url`, `instagram_url` phải đúng tên miền tương ứng.
- 5 trường CTA (`messenger_link`, `tiktok_shop_link`, `zalo_link`, `instagram_link`, `hotline`) được chuẩn hóa qua `services/cta_service.py`.
- `template_id` phải tồn tại trong bảng `templates`, nếu không trả `404`.
- Trạng thái dự án: `draft` → `deploying` → `published` hoặc `failed`; dự án đã xóa mềm (`deleted`) không xuất hiện trong danh sách và thống kê.

#### 4.3. Định dạng phản hồi

```json
{
  "success": true,
  "data": { }
}
```

```json
{
  "success": false,
  "detail": "Thông báo lỗi thân thiện",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Thông báo lỗi thân thiện",
    "details": []
  }
}
```

#### 4.4. Ví dụ kiểm tra nhanh bằng PowerShell

```powershell
# 1. Đăng nhập và lấy JWT
$login = Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8000/auth/login" `
  -ContentType "application/json" `
  -Body '{"email":"member1@example.com","password":"Password123!"}'
$token = $login.data.access_token

# 2. Gọi API danh sách dự án kèm Bearer token
Invoke-RestMethod -Uri "http://127.0.0.1:8000/projects?page=1&page_size=10" `
  -Headers @{ Authorization = "Bearer $token" }
```

### 5. Hướng dẫn cài đặt & chạy cục bộ (Local Setup)

#### 5.1. Yêu cầu môi trường

- Python 3.11+
- MySQL 8.0 (XAMPP hoặc MySQL Server độc lập)
- Trình duyệt hiện đại; không bắt buộc Node.js vì frontend là HTML/CSS/JS thuần
- `cloudflared` hoặc `ngrok` (tùy chọn) nếu muốn public backend local cho bản demo Vercel

#### 5.2. Cài đặt & cấu hình

1. **Khởi động MySQL** (mở XAMPP Control Panel → Start **MySQL** trên cổng `3306`). Script khởi tạo bên dưới sẽ tự tạo database nếu chưa tồn tại.
2. **Tạo môi trường ảo và cài đặt thư viện:**

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r backend/requirements.txt
   ```

3. **Tạo file biến môi trường** từ file mẫu:

   ```powershell
   Copy-Item backend/.env.example backend/.env
   ```

   Cấu hình tối thiểu trong `backend/.env`:

   ```env
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=
   DB_NAME=ai_landing_page_db

   GEMINI_API_KEY=your_gemini_api_key_here
   GITHUB_TOKEN=your_github_personal_access_token_here
   ```

   > `DB_NAME` phải trùng với tên database thực tế. Với XAMPP mặc định, `DB_USER=root` và `DB_PASSWORD` để trống. `GITHUB_TOKEN` cần quyền `repo` (classic) hoặc quyền đọc/ghi **Contents**, **Pages** và **Administration** (fine-grained).

4. **Khởi tạo database và dữ liệu mẫu:**

   ```powershell
   python backend/scripts/init_db.py
   ```

   Script tự tạo database, 6 bảng, index và seed sẵn 3 tài khoản demo, 3 template cùng 5 dự án mẫu.

5. **Chạy backend:**

   ```powershell
   cd backend
   uvicorn main:app --reload --port 8000
   ```

   - Swagger UI: `http://127.0.0.1:8000/docs`
   - Health check: `http://127.0.0.1:8000/api/health`

6. **Mở frontend:**
   - **Cách 1**: Truy cập `http://127.0.0.1:8000/` (FastAPI phục vụ trực tiếp thư mục `frontend/`).
   - **Cách 2**: Mở thư mục `frontend/` bằng Live Server (cổng `5500`); `js/api.js` tự trỏ API về `http://127.0.0.1:8000`.
   - Không nên mở trực tiếp bằng `file://` vì trình duyệt sẽ chặn CORS.

#### 5.3. Tài khoản demo

| Vai trò | Email | Mật khẩu | Ghi chú |
| :--- | :--- | :--- | :--- |
| Admin | `tiendat.admin@example.com` | `Admin123@` | Tài khoản quản trị mẫu |
| Thành viên 1 | `member1@example.com` | `Password123!` | Có sẵn 3 dự án demo |
| Thành viên 2 | `member2@example.com` | `Password123!` | Có sẵn 2 dự án demo |

### 6. Kiểm thử & tài liệu QA

- Bộ **30 test case** cho module Quản lý dự án: 9 happy path, 17 negative và 4 boundary; kết quả sau sửa lỗi đạt **30/30 PASS (100%)**.
- Nhật ký ghi nhận baseline 28/30, phát hiện và khắc phục 7 lỗi: thiếu validator link mạng xã hội, thiếu cột `deleted_at`, trùng hàm `list_my_projects`, cấu hình `.env`, sai prefix API, thừa trường form và thiếu thư viện.
- Phạm vi kiểm thử: API tạo/danh sách/chi tiết/cập nhật/xóa/upload ảnh, cùng giao diện form tạo chiến dịch, bộ lọc, phân trang và trang chi tiết dự án.
- Tài liệu chi tiết:
  - [Bảng test case module Projects](docs/test_cases_projects_module.md)
  - [Nhật ký kiểm thử module Projects](docs/test_log_projects_module.md)
- Script kiểm thử được chạy cục bộ và đã xóa sau khi xuất nhật ký; kết quả, log terminal và phân tích lỗi được lưu đầy đủ trong hai tài liệu trên.
