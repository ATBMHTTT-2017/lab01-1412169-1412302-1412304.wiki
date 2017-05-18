
# BÁO CÁO BÀI TẬP 1 MÔN AN TOÀN BẢO MẬT HỆ THỐNG THÔNG TIN
# PHÂN QUYỀN CƠ SỞ DỮ LIỆU

## 1) Lược đồ cơ sở dữ liệu
## 2) Tạo user
Để tạo tài khoản ta thực hiện câu lệnh sau: 
`create user <user name> identified by <password> ;`
Ví dụ từ mã nguồn: tạo tài khoản nhân viên NV000 có mật khẩu là 123
`create user NV000 identified by 123;`
## 3) Tạo role
Để tạo ra một role ta thực hiện câu lệnh sau:
`create role <role name>;`
Ví dụ từ mã nguồn: tạo một role có tên là GiamDoc
`create role GiamDoc;`
## 4) DAC (Discretionary Access Control)

## 5) VPD (Virtual Private Databases) 
## 6) OLS ()