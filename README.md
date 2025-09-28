# Local Authentication with Passport.js (Service)

Dự án này minh họa cách triển khai **local authentication** (đăng ký/đăng nhập bằng email và password) sử dụng **Passport.js** theo mô hình **API service** (không có view hiển thị giao diện như website).

---


---

## Các chức năng chính

### 1. Đăng ký
Người dùng có thể đăng ký tài khoản mới.  
![Register success](../public/result/1Post-register-success.png)

![Register success (tiếp)](../public/result/2Post-register-success.png)

Khi email đã tồn tại → báo lỗi.  
![Register failed](../public/result/3Post-register-failed.png)

---

### 2. Đăng nhập
Đăng nhập bằng email và password.  
- Sai thông tin → lỗi:  
  ![Login failed](../public/result/4Post-login-failed.png)

- Đúng thông tin → thành công:  
  ![Login success](../public/result/5Post-login-success.png)

---

### 3. Lấy thông tin profile
- Khi đang đăng nhập:  
  ![Profile success](../public/result/6Get-profile-success.png)

- Khi chưa đăng nhập hoặc session hết hạn:  
  ![Profile failed](../public/result/8Get-profile-failed.png)

---

### 4. Đăng xuất
Người dùng có thể đăng xuất, session bị hủy.  
![Logout success](../public/result/7Get-logout-success.png)

---

## Cách chạy
```bash
# Cài đặt dependencies
npm install

# Chạy server
node app.js

