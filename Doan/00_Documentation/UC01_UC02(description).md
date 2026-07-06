# FR01 - Đăng ký tài khoản

| Mục | Nội dung chi tiết |
| --- | --- |
| **Mã Use Case (UC ID)** | UC-FR-01 |
| **Tên Use Case** | Đăng ký tài khoản người dùng mới |
| **Mô tả tóm tắt** | Cho phép khách truy cập (Khách vãng lai) đăng ký tài khoản mới trên hệ thống bằng cách cung cấp các thông tin cá nhân bắt buộc. |
| **Tác nhân (Actor)** | Khách vãng lai (Guest) |
| Điều kiện tiên quyết<br>

<br>(Pre-conditions) | Người dùng đã truy cập vào trang "Đăng ký tài khoản" của hệ thống và chưa đăng nhập vào bất kỳ tài khoản nào khác. |
| Điều kiện sau khi đạt<br>

<br>(Post-conditions) | Một tài khoản mới được khởi tạo thành công trong cơ sở dữ liệu với trạng thái "Hoạt động". Người dùng được chuyển hướng về trang Đăng nhập. |

---

### LUỒNG SỰ KIỆN (FLOW OF EVENTS)

#### 1. Luồng chính (Main Flow - Happy Path)

| Bước | Hành động của Tác nhân (Actor Action) | Phản hồi của Hệ thống (System Response) |
| --- | --- | --- |
| **1** | Người dùng nhập đầy đủ và hợp lệ các thông tin: Họ tên, Email, Mật khẩu, Xác nhận mật khẩu. | Hệ thống ghi nhận dữ liệu thời gian thực. |
| **2** | Người dùng nhấn nút "Đăng ký". | Hệ thống thực hiện kiểm tra (Validate) dữ liệu: Định dạng email, tính duy nhất của email, độ mạnh của mật khẩu và tính trùng khớp của mật khẩu xác nhận. |
| **3** |  | Hệ thống lưu thông tin tài khoản mới vào Cơ sở dữ liệu và hiển thị thông báo "Đăng ký tài khoản thành công". |
| **4** |  | Hệ thống tự động chuyển hướng người dùng sang trang "Đăng nhập". |

#### 2. Luồng thay thế (Alternative Flows)

*Không có luồng thay thế cho tính năng này.*

#### 3. Luồng ngoại lệ (Exception Flows)

* **EX-01: Dữ liệu nhập vào trống hoặc sai định dạng (Tại bước 2 Luồng chính)**
* Hệ thống phát hiện có trường thông tin bắt buộc bị bỏ trống HOẶC Email không đúng định dạng `user@domain.com`.
* Hệ thống hiển thị thông báo lỗi tại trường tương ứng (Ví dụ: *"Email không đúng định dạng"*, *"Vui lòng nhập Họ Tên"*).
* Giữ nguyên các dữ liệu đã nhập và quay lại Bước 1 Luồng chính.


* **EX-02: Email đã tồn tại trên hệ thống (Tại bước 2 Luồng chính)**
* Hệ thống kiểm tra trong Cơ sở dữ liệu và phát hiện Email này đã được đăng ký trước đó.
* Hệ thống hiển thị thông báo lỗi: *"Email này đã được sử dụng. Vui lòng chọn email khác hoặc Đăng nhập"*.
* Quay lại Bước 1 Luồng chính.


* **EX-03: Mật khẩu không đạt yêu cầu độ mạnh (Tại bước 2 Luồng chính)**
* Hệ thống phát hiện mật khẩu không thỏa mãn quy tắc (Ít hơn 8 ký tự, thiếu chữ hoa, chữ thường, số hoặc ký tự đặc biệt).
* Hệ thống hiển thị thông báo lỗi: *"Mật khẩu phải tối thiểu 8 ký tự, bao gồm ít nhất 1 chữ hoa, 1 chữ thường, 1 chữ số và 1 ký tự đặc biệt"*.
* Quay lại Bước 1 Luồng chính.


* **EX-04: Xác nhận mật khẩu không trùng khớp (Tại bước 2 Luồng chính)**
* Hệ thống phát hiện chuỗi ký tự ở trường "Xác nhận mật khẩu" không giống với trường "Mật khẩu".
* Hệ thống hiển thị thông báo lỗi: *"Mật khẩu xác nhận không khớp. Vui lòng nhập lại"*.
* Quay lại Bước 1 Luồng chính.



---

### CÁC RÀNG BUỘC PHI CHỨC NĂNG & QUY TẮC NGHIỆP VỤ (BUSINESS RULES)

| Mã quy tắc | Tên quy tắc | Mô tả chi tiết |
| --- | --- | --- |
| **BR-01** | Bắt buộc nhập | Tất cả các trường: Họ Tên, Email, Mật khẩu, Xác nhận mật khẩu đều là thông tin bắt buộc (Không được để trống). |
| **BR-02** | Định dạng Email | Hệ thống chỉ chấp nhận email có cấu trúc tiêu chuẩn: `[Tên_User]@[Tên_Miền].[Đuôi_Mở_Rộng]` (Ví dụ: `nguyenvana@gmail.com`). |
| **BR-03** | Độ mạnh Mật khẩu | Mật khẩu phải có độ dài tối thiểu là **8 ký tự**. Phải chứa ít nhất:<br>

<br>- 1 chữ cái viết hoa (A-Z)<br>

<br>- 1 chữ cái viết thường (a-z)<br>

<br>- 1 chữ số (0-9)<br>

<br>- 1 ký tự đặc biệt trong tập hợp: `@, $, !, %, *, ?, &` |
| **BR-04** | Mã hóa dữ liệu | Mật khẩu của người dùng phải được mã hóa (băm - hash) một chiều trước khi lưu xuống Cơ sở dữ liệu để đảm bảo an toàn thông tin. |




# FR-02 - Đăng nhập & Khóa tài khoản
| Mục | Nội dung chi tiết |
| --- | --- |
| **Mã Use Case (UC ID)** | UC-FR-02 |
| **Tên Use Case** | Đăng nhập hệ thống & Xử lý khóa tài khoản |
| **Mô tả tóm tắt** | Cho phép người dùng đã có tài khoản thực hiện đăng nhập vào hệ thống bằng Email và Mật khẩu. Hệ thống sẽ tự động theo dõi số lần đăng nhập sai liên tiếp để tạm khóa tài khoản nhằm ngăn chặn tấn công Brute-force. |
| **Tác nhân (Actor)** | Người dùng chưa đăng nhập (Unauthenticated User) |
| Điều kiện tiên quyết<br>

<br>(Pre-conditions) | Tài khoản của người dùng đã tồn tại trên hệ thống và đang ở trạng thái hoạt động (Active). |
| Điều kiện sau khi đạt<br>

<br>(Post-conditions) | Người dùng đăng nhập thành công, nhận được JWT Token lưu ở phía Client để xác thực cho các yêu cầu tiếp theo, và được chuyển hướng vào giao diện bên trong. |

---

### LUỒNG SỰ KIỆN (FLOW OF EVENTS)

#### 1. Luồng chính (Main Flow - Happy Path)

| Bước | Hành động của Tác nhân (Actor Action) | Phản hồi của Hệ thống (System Response) |
| --- | --- | --- |
| **1** | Người dùng nhập thông tin Email và Mật khẩu vào form đăng nhập. | Hệ thống kiểm tra định dạng Email thông qua HTML5. |
| **2** | Người dùng nhấn nút "Đăng nhập". | Hệ thống xác thực thông tin tài khoản bằng cách đối chiếu Email và Mật khẩu với Cơ sở dữ liệu. |
| **3** |  | Hệ thống xác nhận thông tin chính xác, thiết lập lại bộ đếm số lần đăng nhập sai liên tiếp của tài khoản này về 0 (nếu có). |
| **4** |  | Hệ thống khởi tạo và trả về chuỗi **JWT Token** chứa thông tin định danh của người dùng. |
| **5** | Client nhận và lưu trữ JWT Token vào bộ nhớ của trình duyệt (LocalStorage/SessionStorage). | Hệ thống chuyển hướng người dùng tới trang Tổng quan (Dashboard) hoặc trang trước đó yêu cầu xác thực. |

#### 2. Luồng thay thế (Alternative Flows)

*Không có luồng thay thế cho tính năng này.*

#### 3. Luồng ngoại lệ (Exception Flows)

* **EX-01: Sai định dạng Email tại giao diện (Tại bước 1 Luồng chính)**
* Người dùng nhập chuỗi không tuân thủ định dạng email (Thiếu `@`, thiếu domain,...).
* Trình duyệt (HTML5 validate) tự động chặn sự kiện submit và hiển thị cảnh báo lỗi định dạng của trường nhập liệu mà không gửi yêu cầu lên Server.


* **EX-02: Đăng nhập thất bại do sai thông tin (Tại bước 2 Luồng chính - Số lần sai ít hơn 3)**
* Hệ thống xác thực thấy thông tin mật khẩu không khớp hoặc Email chưa tồn tại.
* Hệ thống **tăng bộ đếm số lần đăng nhập sai liên tiếp của tài khoản này lên 1 đơn vị**.
* Hệ thống hiển thị thông báo lỗi chung chung: *"Email hoặc Mật khẩu không chính xác. Vui lòng thử lại."* (Không chỉ rõ sai trường nào để bảo mật).
* Quay lại Bước 1 Luồng chính.


* **EX-03: Tài khoản bị khóa do đăng nhập sai liên tiếp từ 3 lần (Tại bước 2 Luồng chính)**
* Hệ thống phát hiện tài khoản đã đăng nhập sai liên tiếp **đến lần thứ 3 (hoặc nhiều hơn)**.
* Hệ thống tự động chuyển trạng thái tài khoản sang "Tạm khóa" và thiết lập thời gian hết hạn khóa là **30 giây** kể từ thời điểm hiện tại.
* Hệ thống từ chối đăng nhập và trả về thông báo lỗi: *"Tài khoản của bạn đã bị tạm khóa do nhập sai quá nhiều lần. Vui lòng thử lại sau 30 giây."*


* **EX-04: Cố gắng đăng nhập khi tài khoản đang trong thời gian khóa (Tại bước 2 Luồng chính)**
* Người dùng tiếp tục nhấn đăng nhập khi thời gian khóa 30 giây chưa kết thúc.
* Hệ thống kiểm tra thời gian khóa, từ chối xử lý xác thực mật khẩu và tiếp tục hiển thị thông báo: *"Tài khoản vẫn đang bị tạm khóa. Vui lòng đợi hết thời gian chờ."*



---

### CÁC RÀNG BUỘC PHI CHỨC NĂNG & QUY TẮC NGHIỆP VỤ (BUSINESS RULES)

| Mã quy tắc | Tên quy tắc | Mô tả chi tiết |
| --- | --- | --- |
| **BR-01** | Bắt buộc nhập & Validate giao diện | Trường Email bắt buộc phải sử dụng thẻ `<input type="email">` của HTML5 để tận dụng khả năng tự động validate định dạng của trình duyệt trước khi gửi request. |
| **BR-02** | Bảo mật thông báo lỗi | Hệ thống tuyệt đối không hiển thị chi tiết nguyên nhân thất bại như "Email không tồn tại" hoặc "Sai mật khẩu". Tất cả các lỗi xác thực thông thường phải dùng chung một thông báo mơ hồ để tránh tấn công dò tìm tài khoản (User Enumeration). |
| **BR-03** | Cơ chế Khóa tạm thời (Demo) | Bộ đếm sai liên tiếp được lưu trữ trên hệ thống. Ngay khi đạt ngưỡng `>= 3`, cơ chế khóa 30 giây được kích hoạt. Bộ đếm này chỉ được Reset về `0` khi người dùng thực hiện một lần đăng nhập thành công duy nhất. |
| **BR-04** | Cơ chế Xác thực JWT | Mã JWT Token trả về phải chứa các thông tin mã hóa an toàn. Phía Client (Frontend) có trách nhiệm đính kèm token này vào header của mọi request API cần quyền truy cập theo định dạng: `Authorization: Bearer <token>`. |