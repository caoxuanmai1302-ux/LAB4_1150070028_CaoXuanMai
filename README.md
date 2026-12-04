
# LAB 4 – DIFFIE-HELLMAN VÀ TCP SOCKET

## 1. Thông tin sinh viên

- **Họ và tên:** Cao Xuân Mai
- **MSSV:** 1150070028
- **Học phần:** An toàn và Bảo mật thông tin
- **Tên bài thực hành:** LAB 4 – Trao đổi khóa Diffie-Hellman và TCP Socket
- **Tên project:** `LAB4_DHSocket`

## 2. Giới thiệu và chức năng LAB 4

LAB 4 thực hiện trao đổi khóa Diffie-Hellman giữa Alice và Bob, sử dụng khóa chung để mã hóa và giải mã dữ liệu. Bên cạnh đó, bài thực hành xây dựng ứng dụng giao tiếp Client–Server thông qua TCP Socket.

Các chức năng chính:

- **Alice:** Tạo cặp khóa Diffie-Hellman, lưu khóa công khai và thực hiện trao đổi khóa với Bob.
- **Bob:** Nhận khóa công khai của Alice, tạo khóa của Bob và tính khóa bí mật chung.
- **DESCS:** Sử dụng khóa DES được dẫn xuất từ khóa chung để mã hóa và giải mã văn bản.
- **Socket Server:** Khởi động máy chủ, chờ Client kết nối và nhận thông điệp.
- **Socket Client:** Kết nối đến Server, trao đổi khóa và gửi thông điệp đã mã hóa.
- **Menu chính:** Cho phép mở các chức năng Alice, Bob, DESCS, Socket Server, Socket Client và SQL Server.
- **SQL Server:** Lưu trữ lịch sử thao tác của chương trình.

## 3. Công nghệ sử dụng

| Công nghệ | Mục đích |
|---|---|
| Java JDK 17 | Ngôn ngữ và môi trường chạy chương trình |
| Apache NetBeans | IDE phát triển chương trình |
| Java Swing | Xây dựng giao diện đồ họa |
| Maven | Quản lý project và thư viện |
| Diffie-Hellman | Trao đổi khóa bí mật |
| SHA-256 | Băm và tạo fingerprint |
| DES | Mã hóa và giải mã dữ liệu trong bài 4.1 |
| AES-GCM | Mã hóa và xác thực thông điệp trong bài 4.2 |
| TCP Socket | Giao tiếp giữa Client và Server |
| Microsoft SQL Server | Lưu lịch sử thao tác |
| Microsoft JDBC Driver | Kết nối Java với SQL Server |

## 4. Hướng dẫn cấu hình SQL Server

### Bước 1: Tạo cơ sở dữ liệu

1. Mở SQL Server Management Studio (SSMS).
2. Kết nối đến SQL Server.
3. Mở và chạy script `01_Tao_CSDL.sql` để tạo database `LAB4_DHSocket` và bảng `dbo.EventHistory`.
4. Chạy script `02_Tao_User_SQL.sql` để tạo tài khoản `lab4_user` và cấp quyền truy cập cần thiết.

### Bước 2: Cấu hình kết nối

Thông tin kết nối theo cấu hình bài thực hành:

| Thuộc tính | Giá trị |
|---|---|
| Server | `127.0.0.1` |
| Port | `14333` |
| Database | `LAB4_DHSocket` |
| Login | `lab4_user` |
| Password mẫu | `LabUser@2026` |


### Bước 3: Bật TCP/IP

1. Mở SQL Server Configuration Manager.
2. Chọn **SQL Server Network Configuration**.
3. Chọn **Protocols for [tên instance]**.
4. Bật giao thức **TCP/IP**.
5. Mở Properties của TCP/IP, chọn tab **IP Addresses**.
6. Tại mục **IPAll**, đặt TCP Port là `14333`.
7. Khởi động lại dịch vụ SQL Server.

### Bước 4: Kiểm tra kết nối

- Đăng nhập SQL Server bằng tài khoản đã tạo.
- Mở chương trình Java.
- Chọn chức năng **Kết nối SQL Server**.
- Nhấn **Test Connection** để kiểm tra kết nối.

## 5. Hướng dẫn chạy chương trình bằng NetBeans

1. Mở Apache NetBeans.
2. Chọn **File → Open Project**.
3. Chọn thư mục project `LAB4_DHSocket`.
4. Kiểm tra project đang sử dụng JDK 17.
5. Chờ Maven tải các thư viện cần thiết.
6. Nhấp phải vào project, chọn **Clean and Build** hoặc nhấn `Shift + F11`.
7. Sau khi build thành công, nhấn **Run Project** hoặc `F6`.
8. Chương trình mở giao diện chính `frm_Menu`.
9. Chọn chức năng tương ứng để sử dụng.

Các chức năng có thể mở từ menu chính:

- 4.1 Alice
- 4.1 Bob
- 4.1 DESCS
- 4.2 Socket Server
- 4.2 Socket Client
- Kết nối SQL Server
- Xem lịch sử

## 6. Hướng dẫn chạy riêng Alice, Bob, DESCS, Socket Server và Client

### 6.1. Alice

1. Trong NetBeans, mở package `week_04`.
2. Nhấp phải file `frm_Alice.java`.
3. Chọn **Run File** hoặc nhấn `Shift + F6`.
4. Nhấn **Alice's Key Generate** để tạo khóa và lưu khóa công khai `A.pub`.
5. Sau khi Bob tạo khóa, thực hiện chức năng hiển thị khóa công khai của Bob.
6. Nhấn **Make Secret Key** để tính khóa bí mật chung.
7. Nhấn **Encrypt Secret Key** để dẫn xuất khóa DES.

### 6.2. Bob

1. Nhấp phải file `frm_Bob.java`.
2. Chọn **Run File**.
3. Đảm bảo Alice đã tạo file `A.pub`.
4. Nhấn **Bob's Key Generate** để tạo khóa và lưu khóa công khai `B.pub`.
5. Thực hiện chức năng hiển thị khóa công khai của Alice.
6. Nhấn **Make Secret Key** để tính khóa bí mật chung.
7. Nhấn **Encrypt Secret Key** để dẫn xuất khóa DES.

**Lưu ý:** Cần thực hiện Alice tạo khóa trước, sau đó mới thực hiện Bob tạo khóa.

### 6.3. DESCS

1. Nhấp phải file `frm_DESCS.java`.
2. Chọn **Run File**.
3. Nạp khóa DES đã được tạo từ quá trình trao đổi khóa.
4. Nhập nội dung văn bản cần mã hóa.
5. Chọn **Encrypt** để mã hóa dữ liệu.
6. Sử dụng khóa tương ứng ở phía còn lại và chọn **Decrypt** để giải mã.
7. Kiểm tra nội dung sau giải mã có trùng với văn bản ban đầu hay không.

### 6.4. Socket Server

**Chạy bằng giao diện Swing:**

1. Nhấp phải file `frm_socket_Server.java`.
2. Chọn **Run File**.
3. Giữ cổng mặc định `12345`.
4. Nhấn **Start** để khởi động Server.
5. Theo dõi nhật ký để kiểm tra trạng thái kết nối, ciphertext nhận được và plaintext sau giải mã.
6. Nhấn **Stop** khi hoàn tất.

**Chạy bằng dòng lệnh CLI:**

1. Nhấp phải file `socket_Server.java`.
2. Chọn **Run File**.
3. Kiểm tra cửa sổ Output hiển thị Server đang lắng nghe cổng `12345`.
4. Giữ Server hoạt động để Client kết nối.
5. Nhấn nút **Stop** trong cửa sổ Output để dừng Server.

### 6.5. Socket Client

**Chạy bằng giao diện Swing:**

1. Đảm bảo Socket Server đã được Start.
2. Nhấp phải file `frm_socket_Client.java`.
3. Chọn **Run File**.
4. Nhập địa chỉ Server (mặc định `127.0.0.1`) và cổng `12345`.
5. Nhấn **Connect** để kết nối.
6. Nhập thông điệp và nhấn **Send to Server**.
7. Kiểm tra nhật ký ở cả Client và Server.
8. Nhấn **Disconnect** khi hoàn tất.

**Chạy bằng dòng lệnh CLI:**

1. Giữ `socket_Server.java` đang chạy.
2. Nhấp phải file `socket_Client.java`.
3. Chọn **Run File**.
4. Nhập thông điệp vào cửa sổ Output của Client và nhấn Enter.
5. Nhập `exit` để kết thúc Client.
6. Kiểm tra cửa sổ Output của Server để xác nhận ciphertext và plaintext sau giải mã.

## 7. Bảng kết quả kiểm thử

Các nội dung đã thực hiện trong phạm vi bài thực hành đều đạt kết quả **PASS**.

| STT | Nội dung kiểm thử | Kết quả |
|---:|---|:---:|
| 1 | Tạo project Maven và chạy chương trình trên NetBeans | **PASS** |
| 2 | Alice tạo và lưu khóa công khai | **PASS** |
| 3 | Bob nhận khóa công khai Alice và tạo khóa của Bob | **PASS** |
| 4 | Alice và Bob tính được khóa bí mật chung | **PASS** |
| 5 | Fingerprint khóa chung ở hai phía trùng khớp | **PASS** |
| 6 | Dẫn xuất khóa DES ở Alice và Bob | **PASS** |
| 7 | Mã hóa và giải mã dữ liệu bằng DESCS | **PASS** |
| 8 | Khởi động Socket Server | **PASS** |
| 9 | Socket Client kết nối đến Server | **PASS** |
| 10 | Hai phía trao đổi khóa Diffie-Hellman | **PASS** |
| 11 | Gửi và nhận thông điệp qua TCP Socket | **PASS** |
| 12 | Mã hóa và giải mã thông điệp bằng AES-GCM | **PASS** |
| 13 | Ngắt kết nối và kết nối lại Client | **PASS** |
| 14 | Kết nối SQL Server và kiểm tra chức năng lưu lịch sử | **PASS** |
| 15 | Mở các chức năng thông qua menu chính | **PASS** |

