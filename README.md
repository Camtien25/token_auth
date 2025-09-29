# Token Auth API

## Giới thiệu
Đây là API xác thực người dùng sử dụng Node.js, Express, MongoDB và JWT. Bạn có thể kiểm thử các chức năng bằng Postman theo hướng dẫn dưới đây.

---
## Cài đặt
1. Clone hoặc tải về dự án.
2. Chạy lệnh cài đặt các package:
   ```powershell
   npm install
   ```
3. Đảm bảo MongoDB đang chạy ở địa chỉ `mongodb://127.0.0.1:27017/sessionAuth`.
4. Khởi động server:
   ```powershell
   node app.js
   ```

## 1. Đăng ký tài khoản
- **URL:** `POST http://localhost:3000/api/auth/register`
- **Body (JSON):**
  ```json
  {
    "username": "admin",
    "email": "abc@gmail.com",
    "password": "12345"
  }
  ```
- **Kết quả thành công:**
![User registered successfully!]
![MongoDB users]
  ```json
  { "message": "User registered successfully!" }

## 2. Đăng nhập
- **URL:** `POST http://localhost:3000/api/auth/login`
- **Body (JSON):**
  ```json
  {
    "username": "admin",
    "email": "abc@gmail.com",
    "password": "12345"
  }
  ```
- **Kết quả thành công:**
![token]
  ```json
  { "token": "<jwt_token>" }
  ```

## 3. Kiểm tra xác thực token
- **Thêm vào các request cần bảo vệ:** Header `Authorization: Bearer <jwt_token>`
![Authorization]
- **Lỗi:**
  - Chưa đăng nhập hoặc Không có token: `{ "error": "Access denied" }` (mã 401)
![Access denied]
  - Token tự tạo, token đã hết hạn hoặc token bị sửa `{ "error": "Invalid token" }`
![Invalid token]

---
## Tác Giả
Nguyễn Ngọc Cẩm Tiên