# Local Passport Auth Service

## Giới thiệu
Repo này thực hành **Authentication bằng Passport Local Strategy** trong Node.js + MongoDB.  
Ứng dụng có các chức năng:
- Đăng ký (Register)
- Đăng nhập (Login)
- Xem profile (Profile)
- Đăng xuất (Logout)

Sử dụng:
- **passport + passport-local** cho xác thực.
- **express-session** để quản lý session.
- **bcryptjs** để hash password.
- **mongoose** để lưu user vào MongoDB.

---

## Cài đặt & Chạy

1. Clone repo:
   ```bash
   git clone https://github.com/Tiuquoai/local_passport_auth_service.git
   cd local_passport_auth_service
# a. Register

Method: POST

URL: http://localhost:3000/auth/register

Body (JSON):

{
  "username": "admin",
  "password": "12345"
}


Kết quả:

{ "message": "User registered successfully" }

**Ảnh test:**  
![Register](public/results/3_register.png)  
![MongoDB sau Register](public/results/3_mongo_register.png)
Trong DB (passport_local_demo.users) user được lưu, password đã được hash bằng bcrypt.

# b. Login

Method: POST

URL: http://localhost:3000/auth/login

Body (JSON):

{
  "username": "admin",
  "password": "12345"
}


Kết quả:

{
  "message": "Logged in successfully",
  "user": {
    "_id": "64a1f7...",
    "username": "admin",
    "password": "$2a$10$...",
    "__v": 0
  }
}
**Ảnh test:**  
![Login](public/results/3_login.png)


# c. Profile

Method: GET

URL: http://localhost:3000/auth/profile

Yêu cầu: Phải login trước, session còn hiệu lực.

Kết quả (VD):

{
  "message": "Profile data",
  "user": {
    "_id": "64a1f7...",
    "username": "admin",
    "password": "$2a$10$...",
    "__v": 0
  }
}
**Ảnh test:**  
![Profile](public/results/3_profile.png)

Nếu chưa login → 401 Not authenticated.

# d. Logout

Method: GET

URL: http://localhost:3000/auth/logout

Kết quả:

{ "message": "Logged out" }


**Ảnh test:**  
![Logout](public/results/3_logout.png)
Session bị huỷ, cookie xoá.
Nếu gọi lại /auth/profile → sẽ nhận 401 Not authenticated.