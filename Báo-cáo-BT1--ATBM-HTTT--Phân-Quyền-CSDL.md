# Tổng quan nội dung:
- Tổng quan về dữ liệu được khởi tạo
- Tạo user
- Tạo role
- Gán user vào role
- Cơ chế DAC

----- Cấp quyền cho user

----- Cấp quyền cho user trên view

----- Cấp quyền thực thi procedure cho user 

- Cơ chế VPD

----- Tạo hàm chính sách

----- Gán hàm chính sách vào bảng dữ liệu

----- Hủy hàm

- Cơ chế OLS
-----
-----
-----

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

**Code demo:**
//lind demo policy1>

# Gán user vào role:

**Câu lệnh thực hiện gán user vào role:**

>`grant <role name> to <user>;`

**Ví dụ từ mã nguồn:**

>`grant GiamDoc to NV000;`

**Code demo:**
//link demo policy2

# Cơ chế DAC

//Giới thiệu về cơ chế  DAC

## a) Cấp quyền cho user:

**Để cấp quyền cho một user ta sử dụng các câu lệnh sau:**
```
create role <role name>;                                            // tạo role
grant create session to <role name>;                                //
grant <role name> to <user>;                                        // gán role cho user
grant <privilege> on <table/view> to <user name> with grant option; // gán quyền cho user
```

+ Privilege = `select`, `insert`, `update`, `delete`
+ Tùy chọn `with grant option` được tạo ra khi bạn muốn người được cấp quyền có thể cấp quyền vừa được cấp cho người khác.

**Ví dụ từ mã nguồn:** 

Tạo ra một role tên là `Truong_Phong_CTY` ,gán cho nhân viên có mã là `NV011` là  `Truong_Phong_CTY` cho phép `Truong_Phong_CTY` được cập nhật và thêm thông tin Dự án:
```
create role Truong_Phong_CTY;                    // tạo ra một role tên là Truong_Phong_CTY
grant create session to Truong_Phong_CTY;  
grant Truong_Phong_CTY to NV011;                 // gán cho nhân viên có mã NV011 là Truong_Phong_CTY
grant update, insert on DuAn to Truong_Phong_CTY // cấp quyền update,insert trên toàn bảng DuAn cho Truong_Phong_CTY
```
**Code demo:** 
//code demo policy 3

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

Tạo view `View_GiamDo`c chứa thông tin dự án gồm (mã dự án, tên dự án, kinh phí, tên phòng chủ trì, tên chi nhánh chủ trì, tên trưởng dự án và tổng chi). Các thông tin này nằm trên nhiều bảng khác nhau. Sau đó gán quyền `select` trên `View_GiamDoc` cho `GiamDoc`:

Đầu tiên, tạo view View_GiamDoc bằng câu lệnh tạo view phía trên.

Sau đó gán quyền `select` trên `View_GiamDoc` cho `GiamDoc`:

>`grant select on View_GiamDoc to GiamDoc;`

**Code demo:** // link code policy 4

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

**Code demo:** // link code demo policy5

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

**Code demo cơ chế VPD:** // link code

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










//-----------------------------------------------------------------------



**Code demo:**
<link demo policy3>

## Cơ chế DAC
+ #### Ví dụ từ mã nguồn: 

>`create or replace view View_GiamDoc `

>`as select da.maDA, da.tenDA, da. kinhPhi, pb.tenphong as tenphongchutri, cn.tenCN as tenchinhanh, nv.hoTen as truongduan , sum(ct.soTien) as ChiPhi`

>`from DuAn da, ChiNhanh cn, NhanVien nv, PhongBan pb, ChiTieu ct`

>`where da.phongChuTri = pb.maPhong and pb.chiNhanh = cn.maCN and da.truongDA = nv.maNV and da.maDA = ct.duAn`

>`group by da.maDA, da.tenDA, da. kinhPhi, pb.tenphong, cn.tenCN, nv.hoTen;`

+ #### Câu lệnh:

>`grant  EXEMPT ACCESS POLICY to GiamDoc;// Người được cấp quyền này sẽ được miễn khỏi tất cả các function RLS`

### Thực hiện cấp quyền cho role GiamDoc trên view View_GiamDoc:

+ #### Ví dụ từ mã nguồn: 

>`grant select on View_GiamDoc to GiamDoc;`

## Policy 5: Chỉ trưởng phòng, trưởng chi nhánh được cấp quyền thực thi stored procedure cập nhật thông tin phòng ban của mình (ĐẶC).

### Giải pháp: Tạo ra 2 procedure và sau đó cấp quyền thực thi cho rơle Trưởng_CN_CTY và Trưởng_Phòng_CTY.

+ #### Procedure 1 dành cho những ai là trưởng chi nhánh thì được phép cập nhật thông tin phòng ban của chi nhánh mình
+ #### Procedure 2 dành cho những ai là trưởng phòng thì được phép cập nhật thông tin phòng ban của mình quản lý

### Tạo procedure 1 có tên là CapNhatThongTin_TruongCN, trong đó dữ liệu đầu vào sẽ là mã phòng cần cập nhật (maPhongCN), tên phòng cập nhật (tenPhongNew) và số lượng nhân viên mà mình mong muốn cập nhật (soNhanVienNew). Kiểm tra nếu là user trưởng chi nhánh thì sẽ lấy ra mã chi nhánh tương ứng, sau đó cập nhật dựa trên mã chi nhánh và mã phòng.

### Tạo procedure 2 có tên là CapNhatThongTin_TruongPhong, trong đó dữ liệu đầu vào sẽ là tên phòng cập nhật (tenPhongNew) và số lượng nhân viên mà mình mong muốn cập nhật (soNhanVienNew). Kiểm tra nếu là trường phòng thì sẽ lấy ra mã phòng tương ứng, sau đó cập nhật dựa trên mã phòng mới được lấy ra.

### Cấp quyền thực thi:

+ #### Ví dụ từ mã nguồn:

>`grant execute on CapNhatThongTin_TruongCN to Truong_CN_CTY;`

>`grant execute on CapNhatThongTin_TruongPhong to Truong_Phong_CTY;`

## Policy 6: Tất cả nhân viên bình thường (trừ trưởng phòng, trưởng chi nhánh và các trưởng dự án) chỉ được phép xem thông tin nhân viên trong phòng của mình, chỉ được xem lương của bản thân (VPD).

### Giải pháp: Tạo ra 2 function (Select_NhanVien, Select_Phong) tương ứng cho 2 policy (S_NhanVien, Phong_NhanVien)

+ #### Function 1 (Select_NhanVien): Trả về vị từ là user là nhân viên bình thường, nếu user là trưởng phòng hoặc là trưởng chi nhánh hoặc là trưởng đề án thì được xem hết dữ liệu ở bảng NhanVien và sau đó gắn vào policy (S_NhanVien) áp dụng cho bảng NhanVien. Ý nghĩa: Cho phép nhân viên chỉ được phép xem lương của chính bản thân mình

+ ### Ví dụ từ mã nguồn: 

>`Select count (*) into num from PhongBan, ChiNhanh, DuAn where user = truongPhong or user = truongChiNhanh or user = truongDA;`

>` if (num > 0) then`

>`  RETURN '';`

+ #### Function 2 (Select_Phong): Trả về vị từ là maPhong ứng với user là nhân viên bình thường, nếu user là trưởng phòng hoặc là trưởng chi nhánh hoặc là trưởng đề án thì được xem hết dữ liệu ở bảng NhanVien và sau đó gắn vào policy (Select_Phong) áp dụng cũng cho bảng NhanVien. Ý nghĩa: Lấy ra những nhân viên cùng phòng ban.

## Policy 7: Trưởng dự án chỉ được phép đọc, ghi thông tin chi tiêu của dự án mình quản lý (VPD).

### Giải pháp: Tạo ra 1 function (Select_CHITIEU) trả về vị từ là DUAN ứng với user là trưởng dự án, nếu user là trưởng phòng thì được xem hết thông tin ở bảng ChiTieu và sau đó gắn vào policy (Select_CHITIEU) để áp dụng cho bảng ChiTieu. Ý nghĩa: Trưởng dự án chỉ được phép đọc, ghi thông tin chi tiêu của dự án mình quản lý

+ ### Ví dụ từ mã nguồn: 

>`Select count (*) into num from PhongBan where user = truongPhong`
>` if (num > 0) then`
>`  RETURN '';`

## Policy 8: Trưởng phòng chỉ được phép đọc thông tin chi tiêu của dự án trong phòng ban mình quản lý. Với những dự án không thuộc phòng ban của mình, các trưởng phòng được phép xem thông tin chi tiêu nhưng không được phép xem số tiền cụ thể (VPD).

### Giải pháp: Tạo ra 1 function (Select_ChiTieu_TruongPhong) trả về vị từ là DUAN ứng với user là trưởng phòng của dự án trong phòng ban mình và sau đó gắn vào policy (S_ChiTieu_TruongPhong) để áp dụng cho bảng ChiTieu. Ý nghĩa: Trưởng phòng chỉ được phép đọc thông tin chi tiêu của dự án trong phòng ban mình quản lý

## Policy 9: Mỗi dự án trong công ty có các mức độ nhạy cảm được đánh dấu bao gồm “Thông thường”, “Giới hạn”, “Bí mật”, “Bí mật cao”. Mỗi dự án có thể thuộc quyền quản lýcủa tổng công ty hoặc của 1 trong 3 chi nhánh “Tp.Hồ Chí Minh”, “Hà Nội”, “Đà Nẵng”. Mỗi dự án có thể liên quan đến các phòng ban: “Nhân sự”, “Kế toán”, “Kế hoạch”. Trưởng chi nhánh được phép truy xuất tất cả dữ liệu chi tiêu của dự án của tất cả các phòng ban thuộc quyền quản lý của mình. Trưởng chi nhánh Hà Nội được phép truy xuất dữ liệu của chi nhánh Hà Nội và tất cả các chi nhánh khác. Trưởng phòng được phép đọc dữ liệu dự án của tất cả phòng ban nhưng chỉ được phép ghi dữ liệu dự án thuộc phòng của mình. Nhân viên chỉ được đọc dữ liệu dự mình tham gia (OLS).
### 9.1 Tạo các thành phần policy.

#### Tạo các level “Thông thường”, “Giới hạn”, “Bí mật”, “Bí mật cao”.

+ ### Ví dụ từ mã nguồn: 

>`BEGIN`

>`sa_components.create_level (policy_name => 'ACCESS_DUAN', long_name => 'THONGTHUONG', short_name => 'TT',level_num => 500);`

>`END;`

#### Tạo các compartment “Nhân sự”, “Kế toán”, “Kế hoạch”.

+ ### Ví dụ từ mã nguồn:

>`EXECUTE sa_components.create_compartment ('ACCESS_DUAN',1000,'NS','NHANSU');`

#### Tạo 1 Group cha (TONGCTY) và 3 group con (DaNang, HoChiMinh, HN).

+ ### Ví dụ từ mã nguồn:

>`EXECUTE sa_components.create_group ('ACCESS_DUAN',2000,'DN','DANANG','TCT');`

#### Tạo ra các label tương ứng

+ ### Ví dụ từ mã nguồn:

>`EXECUTE sa_label_admin.create_label ('ACCESS_DUAN',100,'GH');`

### 9.2 Trưởng chi nhánh được phép truy xuất tất cả dữ liệu chi tiêu của dự án của tất cả các phòng ban thuộc quyền quản lý của mình.

#### Gán nhãn cho dữ liệu bảng ChiTieu

+ ### Ví dụ từ mã nguồn:

>`UPDATE CHITIEU SET OLS_DUAN = char_to_label ('ACCESS_DUAN', 'GH:KH:DN')`

>`WHERE MACHITIEU = 'CT101';`

##### Sau đó gán nhãn cho các user là Trưởng chi nhánh

+ ### Ví dụ từ mã nguồn:

>`BEGIN`

>`sa_user_admin.set_user_labels`

>`(policy_name => 'ACCESS_DUAN',`

>`user_name => 'NV001',`

>`max_read_label => 'BMC:NS,KT,KH:DN',`

>`max_write_label => 'BMC:NS,KT,KH:DN',`

>`min_write_label => 'GH',`

>`def_label => 'BMC:NS,KT,KH:DN',`

>`row_label => 'BMC:NS,KT,KH:DN');`

>`END;`

#### Cấp quyền select trên bảng ChiTieu cho các Trưởng chi nhánh

+ ### Ví dụ từ mã nguồn:

>`grant select on ChiTieu to Truong_CN_CTY;`

### 9.3 Trưởng chi nhánh Hà Nội được phép truy xuất dữ liệu của chi nhánh Hà Nội và tất cả các chi nhánh khác.

### 9.4 Trưởng phòng được phép đọc dữ liệu dự án của tất cả phòng ban nhưng chỉ được phép ghi dữ liệu dự án thuộc phòng của mình.

#### Gán nhãn cho dữ liệu bảng DuAn

+ ### Ví dụ từ mã nguồn:

>`UPDATE DUAN SET OLS_DUAN = char_to_label ('ACCESS_DUAN', 'GH:KH:DN')`

>`WHERE mada = 'DA002';`

##### Sau đó gán nhãn cho các user là Trưởng phòng

+ ### Ví dụ từ  mã nguồn

>`BEGIN`

>`sa_user_admin.set_user_labels`

>`(policy_name => 'ACCESS_DUAN',`

>`user_name => 'NV031',`

>`max_read_label => 'BMC:NS,KT,KH:DN',`

>`max_write_label => 'BMC:NS:DN',`

>`min_write_label => 'GH',`

>`def_label => 'BMC:NS,KT,KH:DN',`

>`row_label => 'BMC:NS:DN');`

>`END;`

### 9.5 Nhân viên chỉ được đọc dữ liệu dự mình tham gia.

## Policy 10: Mỗi thông tin thu chi sẽ được đánh dấu các mức độ “Nhạy cảm”, “Không nhạy cảm”, “Bí mật” và thuộc các nhóm như “Lương”, “Quản lý”, “Vật liệu”. Nhân viên phụ trách đủ các lĩnh vực, có cấp độ phù hợp mới được phép truy xuất dữ liệu thu chi. Ngoài ra, mỗi thông tin thu chi còn quy định cấp “Quản lý” hay “Nhân viên” để xác định dữ liệu này thuộc cấp quản lý của nhân viên hay quản lý dự án. Quản lý có thể xem tất cả thông tin thu chi của nhân viên (OLS).

#### Tạo các level “Nhạy cảm”, “Không nhạy cảm”, “Bí mật”.

+ ### Ví dụ từ mã nguồn: 

>`EXECUTE sa_components.create_LEVEL ('ACCESS_CHITIEU',1000,'KNC','KHONGNHAYCAM');`

#### Tạo các compartment “Lương”, “Quản lý”, “Vật liệu”.

+ ### Ví dụ từ mã nguồn: 

>`EXECUTE sa_components.create_COMPARTMENT ('ACCESS_CHITIEU',1000,'LU','LUONG');`

### 10.1 Nhân viên phụ trách đủ các lĩnh vực, có cấp độ phù hợp mới được phép truy xuất dữ liệu thu chi.



### 10.2 Ngoài ra, mỗi thông tin thu chi còn quy định cấp “Quản lý” hay “Nhân viên” để xác định dữ liệu này thuộc cấp quản lý của nhân viên hay quản lý dự án. Quản lý có thể xem tất cả thông tin thu chi của nhân viên.
