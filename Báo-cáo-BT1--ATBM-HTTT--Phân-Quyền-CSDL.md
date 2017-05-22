# Tổng quan nội dung:
- Tổng quan về dữ liệu được khởi tạo
- Tạo user
- Tạo role
- Gán user vào role
- Cơ chế DAC
- Cơ chế VPD
- Cơ chế OLS

# Tổng quan  về dữ liệu được khởi tạo

+ User NV000 là Giám Đốc
+ User NV001, NV101, NV201, NV301,... là các Trưởng chi nhánh
+ User NV011, NV021, NV031, NV011, NV021, NV031, NV041, NV111, NV121, NV131,... là các Trưởng phòng
+ User NV112, NV212, NV142, NV332, NV422,... là các Trưởng đề án
+ User NV012, NV022, NV042, NV043, NV113, NV122, NV143, NV213, NV232, NV243, NV333 là các Nhân viên bình thường

# Tạo user 

**Câu lệnh tạo user:**

>`create user <user name> identified by <password>;`

**Ví dụ từ mã nguồn:**

>`create user NV401 identified by 123;`

# Tạo role:
**Câu lệnh tạo role:**

>`create role <role name>;`

**Ví dụ từ mã nguồn:** Tạo ra một role có tên là GiamDoc

>`create role GiamDoc;`

# Gán user vào role:

**Câu lệnh thực hiện gán user vào role:**

>`grant <role name> to <user>;`

**Ví dụ từ mã nguồn:**

>`grant GiamDoc to NV000;`

# Cơ chế DAC

+ Người dùng có thể bảo vệ những gì thuộc về mình

+ Chủ của dữ liệu sẽ có toàn quyền trên dữ liệu đó

+ Chủ của dữ liệu có quyền định nghĩa các loại truy cập đọc/ghi/thực thi (read/write/execute/…) và gán những quyền đó cho những người dùng khác.

## a) Cấp quyền cho user:

**Để cấp quyền cho một user ta sử dụng các câu lệnh sau:**
```
create role <role name>;                                            // tạo role
grant create session to <user hoặc role name>;                      // tạo kết nối cho user hoặc cho cả nguyên role
grant <role name> to <user>;                                        // gán role cho user
grant <privilege> on <table/view> to <user name> with grant option; // gán quyền cho user
```

+ Privilege = `select`, `insert`, `update`, `delete`
+ Tùy chọn `with grant option` được tạo ra khi bạn muốn người được cấp quyền có thể cấp quyền vừa được cấp cho người khác.

**Ví dụ từ mã nguồn:** 

Tạo ra một role tên là `Truong_Phong_CTY` ,gán cho nhân viên có mã là `NV011` là  `Truong_Phong_CTY` cho phép `Truong_Phong_CTY` được cập nhật và thêm thông tin Dự án:

```
create role Truong_Phong_CTY;                    // tạo ra một role tên là Truong_Phong_CTY
grant create session to Truong_Phong_CTY;        // tạo kết nối cho role Truong_Phong_CTY
grant Truong_Phong_CTY to NV011;                 // gán cho nhân viên có mã NV011 là Truong_Phong_CTY
grant update, insert on DuAn to Truong_Phong_CTY // cấp quyền update,insert trên toàn bảng DuAn cho Truong_Phong_CTY
```

## b) Cấp quyền trên view cho user:

Để user có thể xem những thông tin nhất định trên nhiều bảng khác nhau, đầu tiên chúng ta cần tạo một view, sau đó cấp quyền truy cập trên view đó cho user nhất định.

**Tạo view:**

Câu lệnh tạo view như sau: 
```
create or replace view <view name> 
as select <column> 
from <table> 
where <conditions>
```

**Cấp quyền trên view cho user:**

Câu lệnh cấp quyền trên view cho user như sau: 

> `grant <privilege> on <view name> to <user>;`

**Ví dụ từ mã nguồn:** 

Tạo view `View_GiamDoc` chứa thông tin dự án gồm (mã dự án, tên dự án, kinh phí, tên phòng chủ trì, tên chi nhánh chủ trì, tên trưởng dự án và tổng chi). Các thông tin này nằm trên nhiều bảng khác nhau. Sau đó gán quyền `select` trên `View_GiamDoc` cho `GiamDoc`:

Đầu tiên, tạo view View_GiamDoc bằng câu lệnh tạo view phía trên.

Sau đó gán quyền `select` trên `View_GiamDoc` cho `GiamDoc`:

>`grant select on View_GiamDoc to GiamDoc;`

## c) Cấp quyền truy cập procedure cho user:

Để giúp hạn chế một số quyền thực thi một procedure nào đó, đầu tiên chúng ta tạo một procedure và gán quyền thực thi procedure cho những user nhất định. Và chỉ có những user này được quyền thực thi các procedure đó.

**Tạo procedure:** 

Tham khảo cách tạo procedure tại: https://docs.oracle.com/database/121/LNPLS/create_procedure.htm#LNPLS01373

**Cấp quyền thực thi procedure cho user:**

Để cấp quyền thực thi cho user ta thực hiện câu lệnh sau: 

>`grant execute on <procedure name> to <user>;`

**Ví dụ từ mã nguồn:** 

Cấp quyền thực thi procedure `CapNhatThongTin_TruongPhong` cho user `Truong_CN_CTY`

> `grant execute on CapNhatThongTin_TruongCN to Truong_CN_CTY;`

# Cơ chế VPD

VPD là cơ chế AC của Oracle giúp điều khiển truy cập dựa trên nội dung dữ liệu (content-based access control). Cơ chế này giúp chúng ta hạn chế tạo ra các view và  gán quyền trên các view đó. Nó giúp tạo và ép thỏa một chính sách bảo mật trên bảng.

Tạo VPD gồm 3 bước: 
+ Tạo hàm chính sách(policy)
+ Gán chính sách vào bảng dữ liệu
+ Hủy hàm (nếu có)

Trong phần này, chúng ta sẽ cùng xét thẳng ví dụ demo để hiểu hơn. Đối với các đoạn code bên dưới, mỗi dòng code đều được chú thích về chức năng của nó. 

### Tạo hàm chính sách:
```
CREATE OR REPLACE FUNCTION Select_NhanVien ( // Select_NhanVien là tên function    
p_schema IN VARCHAR2 DEFAULT NULL,
p_object IN VARCHAR2 DEFAULT NULL)
RETURN VARCHAR2 
AS
BEGIN
SELECT COUNT (*) INTO num from PhongBan, ChiNhanh, DuAn 
WHERE user = truongPhong OR user = truongChiNhanh OR user = truongDA;
IF (num > 0) THEN                          // nếu là  trưởng phòng, trưởng chi nhánh hoặc trưởng dự án thì được xem tất cả
RETURN '';                                           
ELSE                                       // ngược lại chỉ xem được thông tin của user đó
RETURN 'USER=maNV';                          
END IF;
EXCEPTION
      WHEN OTHERS THEN RETURN '1 = 0';
END;
```

### Gán chính sách vào bảng dữ liệu:
```
BEGIN 
DBMS_RLS.add_policy
(object_schema => ‘sys_bt1’,               // tên schema mà bạn muốn thực hiện chính sách bảo vệ 
                                           // (trường hợp này là sys_bt1)
object_name => ‘NhanVien’,                 // đối tượng mà bạn muốn bảo vệ (trường hợp này là bảng NhanVien)
policy_name => 'S_NhanVien',               // tên policy (trường hợp này là S_NhanVien)
function_schema => 'sys_bt1',              // cho biết schema nào sở hữu policy này (trường hợp này là sys_bt1)
policy_function => 'Select_NhanVien',      // tên function được tạo phía trên (trường hợp này là Select_NhanVien)
sec_relevant_cols=>'Luong',                // cho phép nhân viên chỉ được xem "lương" của mình mà 
                                           // không xem được của người khác
sec_relevant_cols_opt=>dbms_rls.ALL_ROWS); // cho phép thấy tất cả dòng dữ liệu thỏa câu truy vấn
                                           // nhưng những dòng không được phép thấy hiển thị giá trị null
END;
```

### Hủy hàm:
```
BEGIN
DBMS_RLS.drop_policy
(object_schema => 'sys_bt1',              // tên schema mà bạn muốn xóa hàm chính sách                                          
object_name => 'NhanVien',                // đối tượng mà bạn muốn xóa hàm chính sách                                  
policy_name => 'S_NhanVien');             // tên hàm chính sách muốn xóa
END;
```

# Cơ chế OLS (Oracle Label Security)

OLS (Oracle Label Security) dựa trên cơ chế MAC giúp điều khiển việc truy xuất nội dung của các dòng dữ liệu bằng cách so sánh nhãn của hàng dữ liệu với nhãn và quyền của user. Khi chủ thể truy cập đối tượng dữ liệu, nguyên tắc `no read-up + no write down` được đảm bảo để tránh dữ liệu có độ nhạy cảm cao được truy xuất bởi chủ thể có độ tin cậy thấp.

Tạo chính sách OLS gồm:
+ Tạo chính sách OLS
+ Định nghĩa các thành phần mà một nhãn thuộc chính sách trên có thể có
+ Tạo nhãn dữ liệu (level, compartment, group)
+ Gán chính sách lên bảng hoặc schema muốn bảo vệ
+ Gán nhãn người dùng

Ở mỗi phần, chúng ta sẽ dùng code mẫu có chú thích để trực quan và dễ hiểu hơn.

### Hướng dẫn cài đặt OLS và cấu hình sử dụng OLS: // link

### a) Tạo chính sách OLS:

**Ví dụ:** tạo chính sách có tên là `ACCESS_CHITIEU` trên schema `bt_dba` và bảng `CHITIEU` với table_option là `NO_CONTROL`
```
BEGIN
sa_policy_admin.apply_table_policy
(policy_name => 'ACCESS_CHITIEU' 
schema_name => 'bt_dba',
table_name => 'CHITIEU',
table_options => 'NO_CONTROL');
END;
```

Optine `NO_CONTROL` giúp cho chính sách OLS chưa được áp dụng. Sau khi định nghĩa thành phần nhãn và tạo nhãn cho dữ liệu thì chúng ta sẽ option này.

### b)	Định nghĩa các thành phần mà một nhãn thuộc chính sách nên có

Định nghĩa một nhãn nghĩa là định nghĩa 3 thứ: `level`, `compartment` và `group`. Định nghĩa level là bắt buộc phải có nếu muốn tạo nhãn, còn compartment và group là tùy chọn thêm, có hoặc không đều được. 

**Định nghĩa level:**
 
Level dùng để biểu diễn độ nhạy cảm của dữ liệu. Level có giá trị `level_num` càng cao thì độ nhạy cảm càng lớn. Oracle hỗ trợ 10.000 level trong một chính sách vì vậy `level_num` có giá trị từ 0-9999.

_Câu lệnh dùng để tạo level:_
```
EXECUTE
sa_components.create_LEVEL
(policy_name => 'ACCESS_CHITIEU', 
level_num  => 1000,
short_name  => 'KNC',
long_name  => 'KHONGNHAYCAM'
); 
```
_Hoặc tạo ngắn gọn như sau:_

> `EXECUTE sa_components.create_LEVEL ('ACCESS_CHITIEU',1000,'KNC','KHONGNHAYCAM');`

**Định nghĩa compartment:**

Compartment giúp phân loại dữ liệu theo lĩnh vực, chuyên ngành, dự án,… Compartment không thể hiện độ nhạy cảm của dữ liệu, không liên quan đến chỉ số `level_num` phía trên. Giá trị của nó dùng để quy định thứ tự hiển thị của các compartment trong một label. Oracle hỗ trợ 10.000 compartment trong một chính sách vì vậy `comp_num` có giá trị từ 0-9999. 

_Câu lệnh dùng để tạo compartment:_
```
EXECUTE
sa_components.create_COMPARTMENT 
(policy_name   => 'ACCESS_CHITIEU', 
comp_num       => 1000,
short_name     => 'LU',
long_name      => 'LUONG', 
);
```
_Hoặc có thể tạo ngắn gọn như sau:_

> `EXECUTE sa_components.create_COMPARTMENT ('ACCESS_CHITIEU',1000,'LU','LUONG');`

**Định nghĩa group:**

Group giúp phân loại dữ liệu theo cấp độ người dùng, cũng không liên quan đến độ nhạy cảm (level_num) của dữ liệu. Giá trị của nó dùng để quy định thứ tự hiển thị của các group trong một label. Oracle hỗ trợ 10.000 group trong một chính sách vì vậy `group_num` có giá trị từ 0-9999. 

_Câu lệnh dùng để tạo group:_
```
EXECUTE 
sa_components.create_GROUP
(policy_name   => 'ACCESS_CHITIEU', 
group_num       => 1000,
short_name     => 'NV',
long_name      => 'NHANVIEN', 
parent_ name => ‘QL’
);
```
_Hoặc có thể tạo ngắn gọn như sau:_

> `EXECUTE sa_components.create_GROUP ('ACCESS_CHITIEU',1000,'NV','NHANVIEN','QL');`

### c) Tạo nhãn dữ liệu

Chúng ta sẽ tạo ra các nhãn theo nhu cầu từ các level, compartment và group được tạo phía trên. 

Chú ý: giá trị value được nghi từ trái sang phải theo thứ tự `level:compartment:group`

_Các câu lệnh dùng để tạo nhãn dữ liệu:_ 

Ví dụ tạo nhãn định nghĩa rằng, bất cứ dòng dữ liệu nào được gán nhãn này thuộc cấp NHÂN VIÊN (NV), chi tiêu cho LƯƠNG(LU) và dữ liệu này KHÔNG NHẠY CẢM (KNC)
```
EXECUTE 
sa_components.create_LABEL
(policy_name   => 'ACCESS_CHITIEU', 
label_tag      => 17000,
label_value  => 'KNC:LU:NV'
);
```
_Hoặc có thể tạo ngắn gọn như sau:_

> `EXECUTE sa_label_admin.create_label ('ACCESS_CHITIEU',17000,'BM:LU:NV');`

### d)	Áp dụng chính sách

**Gán label cho dữ liệu:**

Có nhiều cách để tạo nhãn trên dòng dữ liệu:
+ C1:  Gán cụ thể thông qua câu lệnh INSERT hay UPDATE
+ C2: Dùng tùy chọn LABEL_DEFAULT
+ C3: Viết hàm phục vụ gán nhãn dữ liệu dựa vào nội dung của dữ liệu. Hàm này thực thi khi INSERT và UPDATE dữ liệu

Tuy nhiên trong ví dụ này, chúng ta sẽ gán nhãn trên dữ liệu bằng cách thứ 1

_Câu lệnh gán nhãn cho dữ liệu:_

Ví dụ: gán nhãn dữ liệu này là dữ liệu thuộc dữ liệu chi tiêu cho LƯƠNG (LU) và KHÔNG NHẠY CẢM (KNC)
```
UPDATE chitieu 
SET ols_chitieu=char_to_label ('ACCESS_CHITIEU', 'KNC:LU:')
WHERE MACHITIEU = 'CT101';
```

### e)	Gán label cho user:

Ví dụ: user NV113 được gán nhãn là KNC:LU

// Nhớ chú thích lại trong file script phần này là gán label ko phải gán level)>
```
BEGIN
sa_user_admin.set_user_labels
(policy_name => 'ACCESS_CHITIEU',
user_name => 'NV113',
max_read_label => 'KNC:LU',
max_write_label => '',
min_write_label => '',
def_label => 'KNC:LU,QL,VL:',
row_label => '');
END;
```

// <Chỗ này thêm phần giải thích nguyên tắc đọc và nguyên tắc ghi khi so sánh>

Chú ý: 
+ User không thể ghi dữ liệu có level < minimum level của user
+ User không thể ghi dữ liệu có level > current session level của user.
+ User chỉ có thể đọc dữ liệu có level < minimum level của user.

**Kiểm tra thực thi chính sách:**

Thực hiện thay đổi table_option phía trên. Đầu tiên chúng ta thực hiện xóa chính sách sau đó apply lại.

_Để xóa chính sách:_
```
BEGIN
sa_policy_admin.REMOVE_table_policy
(policy_name => 'ACCESS_CHITIEU',
schema_name => 'bt_dba',
table_name => 'CHITIEU');
END;
```
Để apply lại chính sách với table_option là `READ_CONTROL`,`WRITE_CONTROL`,`CHECK_CONTROL`
```
BEGIN
sa_policy_admin.APPLY_table_policy
(policy_name => 'ACCESS_CHITIEU',
schema_name => 'bt_dba',
table_name => 'CHITIEU',
table_options =>
'READ_CONTROL,WRITE_CONTROL,CHECK_CONTROL');
END;
```