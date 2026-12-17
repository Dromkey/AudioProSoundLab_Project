# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS - SOFTWARE REQUIREMENTS SPECIFICATION)
## HỆ THỐNG BÁN LOA MÁY TÍNH VÀ THIẾT BỊ HI-RES AUDIOPRO SOUNDLAB
*(Dựa trên chuẩn IEEE 830 - Học phần: Chuyên đề chuyên sâu PTPM 1 - ĐH Nguyễn Tất Thành)*

---

### THÔNG TIN DỰ ÁN
- **Tên dự án:** Hệ thống bán loa máy tính và thiết bị Hi-Res AudioPro SoundLab
- **Sinh viên thực hiện:** Nguyễn Quốc Bảo - MSSV: 2200007681 (Nhóm trưởng)
- **Lớp / Trường:** Đại học Nguyễn Tất Thành

---

## MỤC LỤC
1. **GIỚI THIỆU (INTRODUCTION)**
   - 1.1 Mục đích tài liệu
   - 1.2 Phạm vi sản phẩm (Product Scope)
   - 1.3 Định nghĩa và từ viết tắt (Definitions & Acronyms)
   - 1.4 Tài liệu tham khảo (References)
2. **MÔ TẢ TỔNG THỂ (OVERALL DESCRIPTION)**
   - 2.1 Góc nhìn sản phẩm (Product Perspective)
   - 2.2 Các tác nhân và đặc trưng người dùng (User Classes & Characteristics)
   - 2.3 Môi trường vận hành (Operating Environment)
   - 2.4 Ràng buộc thiết kế và triển khai (Constraints)
3. **CÁC TÍNH NĂNG CỤ THỂ CỦA HỆ THỐNG (SYSTEM FEATURES - FUNCTIONAL REQUIREMENTS)**
   - 3.1 Phân hệ Bán hàng tại quầy (POS) & Online Shopping
   - 3.2 Phân hệ Quản lý Kho hàng & Sản phẩm Hi-Res Audio
   - 3.3 Phân hệ Quản trị & Báo cáo Doanh thu
   - 3.4 Bảng tổng hợp Yêu cầu Chức năng (MoSCoW Prioritization)
4. **YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS - NFR)**
   - 4.1 Hiệu năng & Khả năng chịu tải
   - 4.2 Bảo mật và Phân quyền
   - 4.3 Độ tin cậy và Tính khả dụng
   - 4.4 Bảng tổng hợp Yêu cầu Phi chức năng

---

## 1. GIỚI THIỆU (INTRODUCTION)

### 1.1 Mục đích tài liệu
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này mô tả chi tiết các yêu cầu chức năng (FR) và phi chức năng (NFR) cho hệ thống **AudioPro SoundLab** - Chuyên cung cấp giải pháp bán lẻ loa máy tính, thiết bị âm thanh Hi-Res Audio, DAC/AMP và phụ kiện âm thanh cao cấp. Tài liệu này đóng vai trò làm căn cứ kỹ thuật cho đội ngũ phát triển, kiểm thử (QA/QC) và giảng viên đánh giá nghiệm thu sản phẩm.

### 1.2 Phạm vi sản phẩm (Product Scope)
Hệ thống **AudioPro SoundLab** bao gồm 3 phân hệ chính:
1. **Phân hệ Bán hàng tại quầy (POS) & Bán lẻ Online:** Hỗ trợ thu ngân lập hóa đơn, quét mã vạch sản phẩm Hi-Res, tra cứu thông số kỹ thuật âm thanh (tần số, trở kháng, chuẩn giải mã), thanh toán và in hóa đơn tức thời.
2. **Phân hệ Quản lý Kho hàng (Inventory):** Nhập hàng từ các thương hiệu âm thanh (Sony, Edifier, Audioengine, Fiio...), kiểm kê số lượng tồn kho, cảnh báo tồn kho tối thiểu và quản lý thời hạn bảo hành thiết bị.
3. **Phân hệ Quản trị & Báo cáo (Admin & Reporting):** Thống kê doanh thu theo ngày/tháng/nhân viên, quản lý danh mục thiết bị Hi-Res, phân quyền tài khoản (Admin, Thu ngân, Thủ kho).

### 1.3 Định nghĩa và từ viết tắt (Definitions & Acronyms)
- **SRS:** Software Requirements Specification (Đặc tả yêu cầu phần mềm).
- **POS:** Point of Sale (Điểm bán hàng / Hệ thống tính tiền tại quầy).
- **Hi-Res Audio:** High-Resolution Audio (Tiêu chuẩn âm thanh độ phân giải cao).
- **DAC/AMP:** Digital-to-Analog Converter / Amplifier (Thiết bị giải mã & khuếch đại âm thanh).
- **MoSCoW:** Phương pháp phân loại độ ưu tiên (Must have, Should have, Could have, Won't have).
- **FR:** Functional Requirement (Yêu cầu chức năng).
- **NFR:** Non-Functional Requirement (Yêu cầu phi chức năng).

### 1.4 Tài liệu tham khảo (References)
- Tiêu chuẩn IEEE Std 830-1998 về Xây dựng tài liệu SRS.
- Đề cương học phần: Chuyên đề chuyên sâu PTPM 1 - ĐH Nguyễn Tất Thành.
- Tài liệu quy định định dạng văn bản báo cáo khoa học ĐH Nguyễn Tất Thành.

---

## 2. MÔ TẢ TỔNG THỂ (OVERALL DESCRIPTION)

### 2.1 Góc nhìn sản phẩm (Product Perspective)
**AudioPro SoundLab** là một hệ thống phần mềm độc lập kết hợp giữa bán lẻ trực tiếp tại cửa hàng (POS) và thương mại điện tử. Hệ thống kết nối trực tiếp với Cơ sở dữ liệu tập trung (Centralized Database), máy quét mã vạch (Barcode Scanner), máy in hóa đơn nhiệt (Thermal Printer) và cổng thanh toán điện tử.

### 2.2 Các tác nhân và đặc trưng người dùng (User Classes & Characteristics)
1. **Quản trị viên (Admin):** Toàn quyền truy cập hệ thống, quản lý nhân sự, xem báo cáo tài chính doanh thu, cấu hình danh mục sản phẩm.
2. **Nhân viên Bán hàng / Thu ngân (Cashier):** Sử dụng phân hệ POS để tìm kiếm thiết bị, lập hóa đơn, tính tiền và in hóa đơn cho khách hàng.
3. **Thủ kho (Inventory Manager):** Quản lý phiếu nhập kho, cập nhật số lượng thiết bị âm thanh, kiểm tra hạn bảo hành và số serial thiết bị.
4. **Khách hàng (Customer):** Tra cứu thông tin loa/thiết bị Hi-Res, xem thông số kỹ thuật, đặt hàng online và tích điểm thành viên.

### 2.3 Môi trường vận hành (Operating Environment)
- **Hệ điều hành:** Windows 10/11 (Client POS), Linux / Ubuntu Server (Server backend).
- **Nền tảng phát triển:** Node.js / .NET 8.0 / ReactJS.
- **Cơ sở dữ liệu:** PostgreSQL / SQL Server / MongoDB.
- **Trình duyệt tối ưu:** Google Chrome, Microsoft Edge phiên bản mới nhất.

### 2.4 Ràng buộc thiết kế và triển khai (Constraints)
- Tuân thủ quy định về mã hóa mật khẩu người dùng (BCrypt/SHA-256).
- Giao diện POS phải tối ưu hóa cho màn hình cảm ứng và thao tác phím tắt nhanh.
- Đảm bảo tính nhất quán dữ liệu tồn kho khi có đồng thời giao dịch tại quầy và giao dịch online.

---

## 3. CÁC TÍNH NĂNG CỤ THỂ CỦA HỆ THỐNG (SYSTEM FEATURES)

### Bảng 3.1: Danh mục Yêu cầu Chức năng (Functional Requirements - FR)

| Mã YC | Tên chức năng | Mô tả chi tiết hành vi hệ thống | Độ ưu tiên (MoSCoW) |
| :--- | :--- | :--- | :--- |
| **FR-01** | Đăng nhập hệ thống | Xác thực tài khoản (Username/Password), mã hóa token và phân quyền chức năng tương ứng (Admin, Thu ngân, Thủ kho). | **Must have** |
| **FR-02** | Tra cứu thiết bị Audio | Nhận mã Barcode hoặc tên sản phẩm/thông số Hi-Res, trả về giá bán, tồn kho và chi tiết thông số kỹ thuật. | **Must have** |
| **FR-03** | Lập hóa đơn bán hàng | Cho phép thêm nhiều thiết bị/loa vào giỏ hàng, tự động tính tổng tiền, chiết khấu và thuế VAT. | **Must have** |
| **FR-04** | Thanh toán & In hóa đơn | Xác nhận hình thức thanh toán (Tiền mặt/QR Code/Thẻ), tính tiền thừa, in bill ra máy in nhiệt. | **Must have** |
| **FR-05** | Cập nhật tồn kho tự động| Tự động trừ số lượng thiết bị tồn kho ngay khi giao dịch thanh toán hoàn tất. | **Must have** |
| **FR-06** | Quản lý Nhập kho | Tạo phiếu nhập hàng thiết bị âm thanh từ nhà cung cấp, ghi nhận giá vốn, số lượng và số Serial/Imex. | **Should have** |
| **FR-07** | Cảnh báo tồn kho tối thiểu| Tự động phát cảnh báo cho Quản lý/Thủ kho khi số lượng loa/thiết bị trong kho < 5 sản phẩm. | **Should have** |
| **FR-08** | Báo cáo doanh thu | Thống kê và xuất biểu đồ doanh thu theo ngày, tháng, năm, theo ca làm việc của nhân viên thu ngân. | **Should have** |
| **FR-09** | Quản lý Khách hàng VIP | Quản lý thông tin khách hàng, tích điểm 1% giá trị đơn hàng cho khách hàng thân thiết mua thiết bị Hi-Res. | **Could have** |
| **FR-10** | Sao lưu dữ liệu tự động | Tự động thực hiện Backup Cơ sở dữ liệu định kỳ vào lúc 00:00 hàng ngày để phòng ngừa rủi ro mất dữ liệu. | **Could have** |

---

## 4. YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS - NFR)

### Bảng 4.1: Danh mục Yêu cầu Phi chức năng (NFR)

| Mã YC | Phân loại | Tiêu chí định lượng kiểm thử |
| :--- | :--- | :--- |
| **NFR-01** | **Hiệu năng (Performance)** | Thời gian phản hồi khi quét mã vạch sản phẩm và cập nhật giỏ hàng trên giao diện POS < 0.5 giây/sản phẩm. |
| **NFR-02** | **Độ tin cậy (Reliability)** | Hệ thống hoạt động liên tục 24/7 với độ sẵn sàng (Availability) đạt tối thiểu 99.5%. |
| **NFR-03** | **An toàn dữ liệu (Safety)** | Cơ sở dữ liệu tự động ghi log mọi giao dịch thanh toán; đảm bảo không làm thất thoát đơn hàng khi mất điện đột ngột. |
| **NFR-04** | **Bảo mật (Security)** | Mật khẩu người dùng được mã hóa băm chuẩn BCrypt hoặc SHA-256; giao tiếp API sử dụng HTTPS và JWT Token. |
| **NFR-05** | **Tính khả dụng (Usability)** | Giao diện phân hệ POS thiết kế tối giản, hỗ trợ thao tác hoàn toàn bằng phím tắt (F1-F12), giúp nhân viên thành thạo trong 15 phút training. |

---

## HƯỚNG DẪN TRÌNH BÀY TRÊN MICROSOFT WORD 
1. **Khổ giấy:** A4 (210 x 297 mm).
2. **Canh lề (Margins):**
   - Top (Trên): 2.5 cm
   - Bottom (Dưới): 2.0 cm
   - Left (Trái): 2.0 cm (hoặc 3.0 cm nếu đóng bìa)
   - Right (Phải): 2.0 cm
3. **Font chữ & Định dạng:**
   - Font: Times New Roman
   - Cỡ chữ nội dung: 13 pt
   - Giãn dòng (Line spacing): 1.15 - 1.5 lines
   - Spacing Before/After: 3pt / 3pt
   - Tiêu đề Heading 1: 16pt (Bold), Heading 2: 14pt (Bold).
