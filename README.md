# CienLearning - Hệ thống học tập trực tuyến

Dự án full-stack sử dụng **Spring Boot**, **React**, và **MySQL**.

## Yêu cầu hệ thống

- Docker & Docker Compose (khuyên dùng)
- Hoặc:
  - Java 17+
  - Node.js 18+
  - MySQL 8.0+

## Cài đặt nhanh (Docker Compose)

### 1. Khởi động toàn bộ dự án

```bash
docker-compose up --build
```

Chương trình sẽ chạy trên:
- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:8080/api
- **MySQL**: localhost:3306

### 2. Dừng dự án

```bash
docker-compose down
```

### 3. Xoá toàn bộ dữ liệu (bao gồm database)

```bash
docker-compose down -v
```

---

## Cài đặt cục bộ (Local)

### Backend (Spring Boot)

```bash
cd backend

# Cài đặt dependencies
mvn clean install

# Chạy ứng dụng (yêu cầu MySQL đang chạy)
mvn spring-boot:run
```

**Cấu hình MySQL Local:**
- Host: `localhost:3306`
- Database: `cienlearning`
- Username: `cienlearning_user`
- Password: `cienlearning_password`

Backend chạy trên: http://localhost:8080/api

### Frontend (React)

```bash
cd frontend

# Cài đặt dependencies
npm install

# Chạy development server
npm run dev
```

Frontend chạy trên: http://localhost:5173

### Build Production

```bash
# Frontend
npm run build

# Backend
mvn clean package
```

---

## Cấu trúc thư mục

```
.
├── backend/               # Spring Boot API
│   ├── pom.xml           # Maven dependencies
│   ├── Dockerfile        # Docker configuration
│   └── src/
│       └── main/
│           ├── java/     # Java source code
│           └── resources/
│               └── application.yml  # Spring Boot config
├── frontend/             # React App
│   ├── package.json      # NPM dependencies
│   ├── Dockerfile        # Docker configuration
│   ├── vite.config.js    # Vite configuration
│   └── src/              # React source code
├── docker-compose.yml    # Docker Compose configuration
├── .env.example          # Environment variables example
└── README.md             # This file
```

---

## Biến môi trường

Tạo file `.env` từ `.env.example`:

```bash
cp .env.example .env
```

Chỉnh sửa các giá trị theo nhu cầu.

---

## API Documentation

### Base URL
```
http://localhost:8080/api
```

### Thêm endpoints của bạn tại đây

---

## Troubleshooting

### 1. Port đã được sử dụng

```bash
# Thay đổi port trong docker-compose.yml hoặc .env
```

### 2. MySQL Connection Error

- Kiểm tra MySQL đang chạy: `docker ps`
- Kiểm tra log: `docker-compose logs mysql`

### 3. Frontend không kết nối Backend

- Kiểm tra `VITE_API_URL` trong `.env`
- Kiểm tra Backend đang chạy: `curl http://localhost:8080/api`

---

## Phát triển

### Thêm dependency Backend

```bash
cd backend
# Thêm vào pom.xml
mvn clean install
```

### Thêm package Frontend

```bash
cd frontend
npm install <package-name>
```

---

## Deployment

Xem thư mục `infrastructure/` để cấu hình deployment.

---

## Support

Liên hệ: support@cienlearning.com
