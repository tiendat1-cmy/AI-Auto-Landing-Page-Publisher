## Phân hệ Sinh nội dung AI & Render Giao diện Landing Page (Module 3 - Minh Tuấn)

### 1. Phạm vi chức năng đảm nhiệm
- **Cơ sở dữ liệu & Lịch sử sinh nội dung (`generations`, `projects.raw_json_data`):**
  - Thiết kế và triển khai bảng `generations` lưu trữ `project_id`, `prompt`, `response_json`, trạng thái (`pending`, `success`, `failed`), `error_message` và thời gian tạo; cập nhật cột `raw_json_data` của bảng `projects` với phiên bản JSON đang sử dụng.
- **Tích hợp Google Gemini AI & Xử lý lỗi (`gemini_service.py`, `generation_service.py`):**
  - Đọc khóa API từ biến môi trường (`backend/.env`), gửi prompt ép định dạng trả về JSON chuẩn cấu trúc (`headline`, `subheadline`, `features`, `cta_text`, `primary_color`) và kiểm tra tính hợp lệ trước khi lưu.
  - Bắt lỗi và thử lại có giới hạn (retry with backoff) đối với các lỗi vượt giới hạn quota (`429`), quá thời gian chờ (`timeout`), lỗi kết nối/quá tải (`503`) hoặc JSON sai cấu trúc; trả về thông báo thân thiện cho giao diện.
- **API Sinh nội dung & Render HTML (`POST /projects/{id}/generate`, `html_page_service.py`):**
  - Lấy thông tin chiến dịch từ project, gọi Gemini service sinh nội dung, lưu lịch sử vào `generations` và cập nhật `raw_json_data`.
  - Kết hợp dữ liệu JSON từ Gemini, liên kết mạng xã hội và hình ảnh để thay thế vào placeholder của template HTML đã chọn; thực hiện escape dữ liệu và kiểm tra URL để chống chèn mã độc (XSS), xuất ra file `index.html` hoàn chỉnh.
- **Giao diện Xem trước (`frontend/pages/preview.html`, `frontend/js/preview.js`):**
  - Hiển thị trực tiếp trang `index.html` vừa sinh trong khung xem trước (`iframe`), hỗ trợ chuyển đổi kích thước màn hình (Desktop/Tablet/Mobile), nút **Sinh lại nội dung**, tải/mở tab mới `index.html` và nút **Chuyển sang Deploy**.

### 2. Hướng dẫn chạy kiểm thử độc lập (Module 3)
1. **Kích hoạt môi trường ảo và cấu hình `.env`:**
   ```bash
   # Windows PowerShell (tại thư mục gốc dự án):
   .\venv\Scripts\Activate.ps1
   pip install -r backend/requirements.txt