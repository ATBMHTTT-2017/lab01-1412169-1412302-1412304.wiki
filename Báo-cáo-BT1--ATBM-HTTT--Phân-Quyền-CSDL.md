## 1) Lược đồ cơ sở dữ liệu

## 2) Tạo user

### Để tạo tài khoản ta thực hiện câu lệnh sau:
 
> `create user <user name> identified by <password> ;`

### Ví dụ từ mã nguồn: 

Tạo tài khoản nhân viên NV000 có mật khẩu là 123:

> `create user NV000 identified by 123;`

## 3) Tạo role

### Để tạo ra một role ta thực hiện câu lệnh sau:

> `create role <role name>;`

### Ví dụ từ mã nguồn: 

Tạo một role có tên là GiamDoc
`create role GiamDoc;`
## 4) DAC (Discretionary Access Control)
Để cấp quyền cho một user ta sử dụng các câu lệnh sau:
`create role <role name>; // tạo role`
`grant create session to <role name> //Cấp quyền cho role để tạo một phiên kết nối`
`grant <role name> to <user> // gán role cho user`
`grant <privilege> on <table/view> to <user name> with grant option `
`// privilege = select, insert, update, delete`
`// tùy chọn “with grant option” được tạo ra khi bạn muốn người được cấp quyền có thể cấp quyền vừa được cấp cho người khác.`  
## 5) VPD (Virtual Private Databases) 
## 6) OLS ()