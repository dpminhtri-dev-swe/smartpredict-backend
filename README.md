<div align="center">


  <h1>⚙️ LÕI API SERVER - HỆ THỐNG ATS (NODE.JS) </h1>

  <p align="center">
    <strong>Trái tim điều phối toàn bộ nghiệp vụ ứng tuyển, parse dữ liệu CV, quản lý bài test bảo mật và kết nối đa nền tảng (AI Engine, WebRTC).</strong>
  </p>

  <p align="center">
    <b>🔗 Hệ Sinh Thái Dự Án (Ecosystem links):</b><br/>
    <a href="https://github.com/dpminhtri-dev-swe/smartpredict-frontend">🌐 Frontend (React.js)</a> &nbsp;|&nbsp;
    <a href="https://github.com/dpminhtri-dev-swe/smartpredict-backend">⚙️ Backend (Node.js)</a> &nbsp;|&nbsp;
    <a href="https://github.com/dpminhtri-dev-swe/smartpredict-python-training">🧠 AI/ML Engine (Python)</a>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
    <img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
    <img src="https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=Sequelize&logoColor=white" alt="Sequelize" />
    <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  </p>
</div>

---

## 📖 1. Tổng Quan Lõi Server (Overview)

Thư mục `backend` này chứa toàn bộ mã nguồn của **Core API Server**. Đây là cầu nối duy nhất (Gateway) giữa mọi tương tác chạm tới Giao diện Frontend, Cơ sở dữ liệu MySQL và các mô hình Học máy (Python ML Engine).

**Nhiệm vụ tối thượng của Backend này là:** 
- Đảm bảo tính toàn vẹn dư liệu và quyền truy cập (Authentication/Authorization).
- Xử lý các Buffer file thô (PDF CV, File đề thi Word) siêu tốc.
- Gọi các tác vụ xử lý bất đồng bộ (Background Jobs) gửi qua ChatGPT/LLM để phân loại CV thay sức người. 
- Gọi tới Server Python bằng HTTP Internal network để chấm chi tiết từng bài thi tự luận.

---

## ✨ 2. Các Vai Trò Nổi Bật Đảm Nhận (Core Features)

### 📄 Xử lý Tài liệu & Bóc tách CV (Document Extraction)
- **Tích hợp:** Sử dụng `pdf-parse` cho CV PDF, và `mammoth` cho CV file mềm DOCX. 
- **Công nghệ lõi:** Vận dụng `multer` hứng file buffer, mã hoá file sang chuỗi văn bản thuần và truyền vào Base prompt của OpenAI Models. Từ đó xuất Json Data CV "chỉnh tề" để đưa vào DB.
- **Tiêu chuẩn Background Job:** Xử lý bất đồng bộ để chống block Response khi ứng viên tiến hành nộp hồ sơ, giữ UI luôn phản hồi xoay vòng.

### 📝 Logic Bài thi & Test Automation
- Quản lý luồng Trạng thái bài test: Chưa làm, Đang làm, Đã Hết Giờ, Đã Nộp, Đã Chấm.
- Thiết lập Cron Jobs nội bộ và tính toán Logic thời gian Server-side đảm bảo không thể gian lận hay fake Date từ Client.
- Đồng bộ hàng chục câu trả lời tự luận đóng gói 1 tệp JSON Batch đẩy thẳng sang FastAPI chấm và Cập nhật cột điểm tự động.

### 🎥 Điều phối Cuộc gọi Phỏng vấn 
- Lưu trữ Session Name, UUID và các thông tin Metadata dành riêng cho Phòng Jitsi Room.
- Hứng dữ liệu chuỗi WebM khi phòng Jitsi bị ngắt ghi hình, lưu trữ File Record của User về máy chủ qua Endpoint `/upload-recording`.
- Hỗ trợ gửi thông báo Email tự động cho các bên bằng `NodeMailer`.

---

## 🏗️ 3. Hệ Sinh Thái Kết Nối (Role in Architecture)

Nhìn dưới góc độ Middleware, Backend này đứng ở trọng tâm tuyệt đối:

```mermaid
flowchart LR
    FE(🌐 Front-End React) <==>|REST API / JSON| BE{⚙️ Node.js Backend API}
    BE ==>|SQL Queries / ORM| DB[(MySQL Database)]
    BE <==>|HTTP Dispatch| ML(🧠 Python FastAPI Grader)
    BE -.->|SMTP Protocol| Mail(📨 Email Server)
    BE <==>|API Token| LLM[🤖 OpenAI / LLM Model]
```

---

## 🛠️ 4. Tech Stack Vận Hành Server

- **Ngôn ngữ & Runtime:** Đi thuần túy trên `JavaScript (ES6+)` thông qua `Babel Node` biên dịch ngược, chạy trên `Node.js`.
- **Framework Chính:** `Express.js` ver 5.1.
- **Bảo Mật:** `JSON Web Tokens (JWT)` tạo phiên đăng nhập, `bcryptjs` mã hóa 1 chiều password.
- **Data Base & ORM:** `Sequelize ORM` thần thánh đi kèm bộ Tools `sequelize-cli` cho Migrations và Seeders, kết nối vào `MySQL2`.
- **Tương tác HTTP & Externals:** 
  - Gọi Data ngoài với `@whatwg-node/fetch`, `undici`, `axios`.
  - Kết nối AI Provider: `openai`, `@google/genai`.

---

## 📂 5. Cấu Trúc Thư Mục Tiêu Chuẩn Hiện Đại (MVC Pattern)

Mã nguồn được chẻ nhỏ và tập trung hóa tại `/src`, theo chuẩn `Controller - Service - Repository`:

```text
├── src/
│   ├── config/             # Kết nối Database và biến môi trường
│   ├── controller/         # Xử lý Logic Data và điều phối (Hứng Req/Res)
│   ├── cron/               # Nơi cấu hình các Schedule Jobs chạy ngầm
│   ├── middleware/         # Tầng chặn ở giữa (Check Auth, Check File Upload)
│   ├── migrations/         # Quản lý version các bảng DB DB SCHEMA
│   ├── models/             # Định nghĩa Table Schema cho Sequelize ORM
│   ├── routes/             # Khai báo tất cả Domain Endpoint URLs (API)
│   ├── seeders/            # Khởi tạo dữ liệu mẫu lần đầu chạy DB
│   ├── service/            # 🔥 Logic nghiệp vụ nặng, Query SQL tập trung tại đây
│   └── server.js           # File khởi chạy gốc, hứng Listen PORT.
├── ...
├── .env                    # Biến khóa API bí mật (Chưa push repo)
├── package.json            # Quản lý Module dependencies
```

---

## 🚦 6. Hướng Dẫn Cài Đặt Server (Quick Start)

Dành cho Developers và HR Tech team muốn Host con Server này!

### Bước 1: Chuẩn bị biến Môi Trường
Tạo mới file `.env` ngay tại thư mục root của Backend (ngang hàng src) dựa trên file `.env.example` hoặc các biến bắt buộc:
```env
PORT=8080
DB_HOST=127.0.0.1
DB_USER=root
DB_PASS=your_db_password
DB_NAME=hiring_system
JWT_SECRET=super_secret_key_123
OPENAI_API_KEY=sk-... 
```

### Bước 2: Cài Đặt Source Code 
Yêu cầu: Đã cài đặt Database MySQL và tạo sẵn tên database (Trùng cấu hình file Env). Máy tính đã cài Node.js.

Mở terminal chạy lệnh:
```bash
# 1. Cài đặt các gói Back-end Module
npm install

# 2. Setup hệ thống Folder Temp (Thư mục lưu đệm File tạm)
npm run setup

# 3. Chạy lệnh tạo các Bảng (Tables) vào MySQL thông qua Sequelize:
npx sequelize-cli db:migrate

# (Tuỳ chọn) Đổ dữ liệu Data Testing mẫu vào DB:
npx sequelize-cli db:seed:all
```

### Bước 3: Đánh thức Application
Chạy Server chuẩn bị cho Frontend gọi tới:
```bash
# Chế độ theo dõi Development nóng (Nodemon)
npm start
```

Bạn sẽ thấy Log hiển thị: `🚀 Server is running on port 8080` & `✅ Database connected successfully!`.

---

<p align="center">
  <b>Built for Performance - Robust Architecture for Modern HR Technologies</b>
</p>
