# PYTHON PROGRAMMING ROADMAP

![Roadmap Core](media/image1.png)

## PHẦN 1: CORE PYTHON
* **Công cụ thực hành:** Sử dụng Online Judge [300baicode.vn](https://xn--300bicode-t1a.vn/) để triển khai các khái niệm.
* **Hình thức học:** Pair Programming (Thảo luận trong các buổi học + Tự code ngoài giờ).
* **Mục tiêu đầu ra:**
  * Hiểu sâu về cú pháp của Python, viết shorthand.
  * Nắm vững các khái niệm cốt lõi (core-concept) và kỹ thuật lập trình của Python.
  * Vận dụng và triển khai được các thuật toán CRUD (Create, Read, Update, Delete).
  * Cài đặt các thuật toán cơ bản: Sắp xếp, tìm kiếm, tìm kiếm nhị phân...
  * Hiểu rõ và phân tích được độ phức tạp của một thuật toán (Big O).
* **Hỗ trợ học tập:**
  * Sử dụng **Chatbot AI & AI Agent cơ bản** (ChatGPT, Claude, Gemini...) làm trợ lý giải thích lỗi cú pháp, gợi ý thuật toán và tối ưu hóa mã nguồn trong quá trình học.
* **Quản lý mã nguồn:**
  * Công cụ quản lý phiên bản code: **Git**

---

## PHẦN 2: PYTHON NÂNG CAO & XÂY DỰNG ỨNG DỤNG

![Roadmap Advanced](media/image2.png)

* **Cơ sở dữ liệu (Database):**
  * Hệ quản trị cơ sở dữ liệu: Sử dụng **MySQL** để quản lý dữ liệu quan hệ.
  * Kết nối cơ sở dữ liệu: Dùng thư viện Python (`pymysql` hoặc `mysql-connector-python`) kết nối với MySQL.
  * Triển khai thao tác: Thực hiện **CRUD Python ↔ SQL** (thêm mới, truy vấn, cập nhật, xóa dữ liệu).
* **Xây dựng API (Backend):**
  * Web Backend Framework: Sử dụng **FastAPI** để xây dựng API hiệu năng cao.
  * Router & Request: Định nghĩa các Router, xử lý API endpoints (`GET`, `POST`, `PUT`, `DELETE`).
  * Validate dữ liệu: Sử dụng **Pydantic** để kiểm soát định dạng dữ liệu đầu vào/đầu ra.
  * FastAPI ↔ Database: Kết nối FastAPI với MySQL (Sử dụng ORM như `SQLAlchemy` hoặc `SQLModel`).
* **Lập trình hỗ trợ bởi AI:**
  * Ứng dụng **AI Agent** & **Vibe coding cơ bản** để tăng tốc độ sinh mã và gỡ lỗi.
  * Công cụ hỗ trợ: Trải nghiệm quy trình dev hiện đại với **CODEX, Antigravity, Claude Code...**
  * Tích hợp API: Kết nối API bên thứ ba (gọi API thời tiết, cào dữ liệu, API Telegram Bot...).
* **Build production & Đóng gói:**
  * Đóng gói mã nguồn: Quản lý thư viện phụ thuộc bằng file `requirements.txt` và biến môi trường.
  * Tích hợp Frontend (Tùy chọn): Kết nối API Backend với giao diện người dùng (có thể mở rộng thêm bằng HTML, JS làm Frontend tinh chỉnh sau).
  * Đẩy dự án lên GitHub: Đẩy mã nguồn (Push) lên GitHub để lưu trữ và giới thiệu sản phẩm portfolio.

---

## KINH NGHIỆM & LƯU Ý ĐỂ HỌC HIỆU QUẢ

### 1. Các cột mốc đánh giá năng lực (Checkpoints)
* **Checkpoint 1 (Xong Phần 1):** Giải quyết được tối thiểu **50+ bài tập** trên [300baicode.vn](https://xn--300bicode-t1a.vn/) (đặc biệt là các bài toán liên quan đến mảng, tìm kiếm nhị phân).
* **Checkpoint 2 (Xong Phần 2):** Viết thành công một ứng dụng Console/CLI quản lý dữ liệu (ví dụ: quản lý danh bạ hoặc điểm số) kết nối trực tiếp với MySQL.
* **Checkpoint 3 (Xong Phần 3):** Khởi tạo thành công API bằng FastAPI và kiểm thử thành công các method (GET, POST, PUT, DELETE) thông qua Swagger UI (`/docs`).

### 2. Nguyên tắc "Vibe Coding" đúng nghĩa
* Không sao chép mù quáng code từ các AI Agents (CODEX, Antigravity, Claude Code...).
* Quy tắc bắt buộc: **Đọc, hiểu và giải thích được** logic của từng dòng code do AI sinh ra trước khi commit lên Git. AI hỗ trợ tăng tốc viết code, nhưng tư duy logic là của người học.

### 3. Danh sách thư viện Python trọng tâm cần nắm vững
* **Database Connection:** `pymysql` hoặc `mysql-connector-python`.
* **FastAPI Backend:** `fastapi`, `uvicorn`, `pydantic`.
* **API Integration & Scraping:** `requests`, `beautifulsoup4`, `python-dotenv` (bảo mật khóa API).

---

## ĐỀ TÀI DỰ ÁN CUỐI KHÓA (CHỌN 1 TRONG 3)

### Lựa chọn A: Game Console "Snake" hoặc "Text-based RPG" (Có lưu điểm)
* **Mô tả:** Trò chơi chạy trên Terminal hoặc GUI (sử dụng thư viện `pygame`). Áp dụng OOP để thiết kế các thực thể (Rắn, Mồi, Người chơi, Quái vật).
* **Tính năng nâng cao:** Kết nối với database MySQL để lưu trữ bảng xếp hạng điểm cao nhất (Highscore).

### Lựa chọn B: Ứng dụng Quản lý Tài chính Cá nhân (Fullstack CLI/Web)
* **Mô tả:** Hệ thống nhập, phân loại và tính toán các khoản thu chi.
* **Tính năng nâng cao:** Backend FastAPI xử lý dữ liệu và lưu vào database MySQL. Frontend HTML/JS đơn giản để hiển thị báo cáo dạng bảng hoặc biểu đồ.

### Lựa chọn C: Trình cào dữ liệu thời tiết & Gửi thông báo tự động (AI Agent)
* **Mô tả:** Tự động thu thập dữ liệu thời tiết qua API hoặc Web Scraping.
* **Tính năng nâng cao:** Lưu lịch sử dữ liệu vào MySQL. Sử dụng webhook/API để gửi thông báo thời tiết hoặc cảnh báo thời tiết xấu tự động về Telegram cá nhân.
