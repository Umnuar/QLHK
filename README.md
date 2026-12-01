# DỮ LIỆU CHÍNH SÁCH ĐẮK HÀ (QLHK) — UBND XÃ ĐẮK HÀ

> **Phiên bản chính thức:** v2.0.0 (Bản phát hành Desktop Tauri v2 ổn định)  
> **Nền tảng hỗ trợ:** Windows 10 / Windows 11 (64-bit)  
> **Đơn vị chủ quản:** Ủy ban nhân dân Xã Đắk Hà, Tỉnh Quảng Ngãi  
> **Hạ tầng kết nối:** Mạng diện rộng an toàn qua Cloudflare Tunnel (`qlhk.dulieudakha.vn`)

---

## 1. GIỚI THIỆU TỔNG QUAN
- **Sứ mệnh chuyển đổi số**: **Dữ liệu chính sách Đắk Hà (QLHK v2.0.0)** là giải pháp công vụ số hóa chuyên dụng của UBND Xã Đắk Hà, hợp nhất toàn diện quản lý **Hộ khẩu, Nhân khẩu (QLHK)** và **Chính sách Xã hội (QLCS — Chúc thọ & Hưu trí xã hội)** trên cùng một hệ thống Desktop Tauri v2 siêu nhẹ và máy chủ Rust + PostgreSQL 18.
- **Nghiệp vụ cốt lõi**: Quản lý chi tiết từng hộ gia đình và nhân khẩu theo thôn; theo dõi tình trạng cư trú (thường trú, tạm trú, tạm vắng, đã chuyển đi); tự động đối soát Chúc thọ (nhóm `60–69` xem trước, 8 mốc `70–100+` nhận quà theo ngày/tháng/năm) và Hưu trí xã hội (6 nhóm) từ Sổ hộ khẩu gốc; thống kê đa chiều dân cư, dân tộc, độ tuổi, nghĩa vụ quân sự và chính sách.
- **Đối tượng người dùng chính**:
  - Cán bộ Tư pháp - Hộ tịch, Chính sách xã hội Xã quản lý cơ sở dữ liệu dân cư & chính sách tập trung toàn xã.
  - Cán bộ cơ sở / Trưởng thôn rà soát biến động nhân khẩu, hộ khẩu và đối tượng chính sách theo địa bàn được phân quyền.
  - Thường trực Đảng ủy, HĐND và UBND Xã theo dõi chỉ số dân cư & chính sách phục vụ chỉ đạo điều hành.

## 2. TẢI VỀ BẢN PHÁT HÀNH CHÍNH THỨC (WINDOWS X64)
Cán bộ và các đơn vị trực thuộc tải về bộ cài đặt chính thức v2.0.0 tại liên kết sau:

| Loại tệp | Tên tệp phát hành | Dung lượng | Tải trực tiếp |
| :--- | :--- | :---: | :--- |
| **Bộ cài đặt Windows (NSIS Installer x64)** | `QLHK-Setup-v2.0.0.exe` | ~5.7 MB | [Tải về (.exe)](https://github.com/Umnuar/QLHK/releases/latest/download/QLHK-Setup-v2.0.0.exe) |
| **Chữ ký số xác thực cập nhật (Ed25519 / Minisign)** | `QLHK-Setup-v2.0.0.exe.sig` | 472 B | [Tải chữ ký (.sig)](https://github.com/Umnuar/QLHK/releases/latest/download/QLHK-Setup-v2.0.0.exe.sig) |

> [!NOTE]
> Toàn bộ gói phát hành được ký số Ed25519/Minisign (`57ECF592BC513C69`) và tích hợp tự động cập nhật (Auto-Updater). Xem chi tiết lịch sử thay đổi tại [GitHub Releases](https://github.com/Umnuar/QLHK/releases).

## 3. YÊU CẦU HỆ THỐNG MÁY TRẠM
- **Hệ điều hành**: Microsoft Windows 10 (Build 19041 trở lên) hoặc Windows 11 (64-bit), có sẵn WebView2 Runtime (mặc định có trên Windows 10/11).
- **Phần cứng tối thiểu**:
  - CPU: Intel Core i3 thế hệ 6 / AMD Ryzen 3 trở lên.
  - RAM: Tối thiểu 4 GB (ứng dụng Tauri v2 tiêu thụ dưới 40 MB RAM khi vận hành).
  - Ổ cứng: Trống tối thiểu 200 MB.
- **Màn hình hiển thị**: Tối ưu chuẩn 1920x1080 (Full HD) hoặc tối thiểu 1366x768.
- **Kết nối mạng**: Kết nối Internet để đồng bộ thời gian thực về máy chủ xã (tự động lưu snapshot ngoại tuyến IndexedDB theo phiên làm việc khi mạng gián đoạn).

## 4. HƯỚNG DẪN CÀI ĐẶT & NÂNG CẤP
- **Bước 1**: Tải tệp `QLHK-Setup-v2.0.0.exe` từ bảng tải về ở Mục 2.
- **Bước 2**: Nhấp đúp chuột vào tệp vừa tải để cài đặt tự động (hỗ trợ tiếng Việt, cài trực tiếp trong không gian người dùng `currentUser`, không yêu cầu quyền Administrator).
- **Lưu ý Windows SmartScreen**: Ở lần chạy đầu tiên, nếu Windows hiện cảnh báo bảo vệ màu xanh:
  1. Chọn **"More info"** (*Thông tin khác*).
  2. Chọn **"Run anyway"** (*Vẫn chạy*) để tiếp tục cài đặt.
- **Cập nhật tự động (Auto-Update)**: Ứng dụng tự động kiểm tra phiên bản mới qua kênh HTTPS và xác thực chữ ký số Ed25519/Minisign trước khi tải, theo dõi tiến trình và cài đặt.

## 5. CÁC TÍNH NĂNG NGHIỆP VỤ NỔI BẬT (v2.0.0)
1. **Hợp nhất QLHK & QLCS trên một ứng dụng duy nhất**: Lấy Sổ hộ khẩu gốc làm nguồn dữ liệu chung cho cả Quản lý Hộ khẩu/Nhân khẩu, Chúc thọ (`60–69` xem trước, 8 mốc `70–100+` nhận quà, bộ chọn mốc ngày/tháng/năm) và Hưu trí xã hội (6 nhóm).
2. **Nền tảng Tauri v2 + Rust Backend + PostgreSQL 18**: Giảm hơn 70% RAM so với Electron, font `Be Vietnam Pro` đóng gói offline, giao diện sáng/tối sắc nét và tối ưu 70 điểm hiệu năng đa tầng.
3. **Bảo vệ tuyệt đối số Căn cước công dân (CCCD)**: Mã hóa AES-256-GCM tại máy chủ, tra cứu qua chỉ mục băm mù HMAC-SHA256, mặc định che mờ dạng `••••••••1234` trên giao diện và kiểm toán bắt buộc khi giải mã hoặc xuất đầy đủ.
4. **Nhập/xuất Excel thuần Rust an toàn**: Quy trình nhập 3 bước có ánh xạ cột thông minh, kiểm tra ngày sinh đa định dạng (`DD/MM/YYYY`, `MM/YYYY`, `YYYY`), cảnh báo trùng CCCD, xuất báo cáo chuẩn tiêu ngữ `UBND XÃ ĐẮK HÀ` và chống chèn công thức (CWE-1236).
5. **Khóa lạc quan (OCC), Thùng rác & Đồng bộ ngoại tuyến**: Ngăn ghi đè đồng thời giữa nhiều cán bộ, khôi phục hộ/nhân khẩu đã xóa trong 30 ngày và duy trì snapshot ngoại tuyến theo phiên làm việc.
6. **Dashboard Thống kê & Nhật ký Kiểm toán**: Tổng hợp tức thì KPI dân cư, biểu đồ Donut tương tác, cơ cấu dân tộc/độ tuổi/NVQS/chính sách và nhật ký hoạt động chi tiết từng thao tác.

## 6. HƯỚNG DẪN ĐĂNG NHẬP & KẾT NỐI HỆ THỐNG
- **Khởi động ứng dụng**: Nhấp đúp vào biểu tượng **"Dữ liệu chính sách Đắk Hà"** trên màn hình Desktop hoặc tìm trong menu Start của Windows.
- **Máy chủ kết nối**: Ứng dụng định tuyến sẵn về `qlhk.dulieudakha.vn` qua Cloudflare Tunnel, không cần cấu hình IP hay cổng thủ công.
- **Tài khoản truy cập**: Cán bộ sử dụng tên đăng nhập và mật khẩu do Tổ Quản trị CNTT / Văn phòng UBND Xã Đắk Hà cấp phát theo vai trò và địa bàn thôn.

## 7. AN TOÀN THÔNG TIN & BẢN QUYỀN SỞ HỮU
- **Bản quyền phần mềm**: Toàn bộ bản quyền phần mềm, cấu trúc dữ liệu và tài liệu kỹ thuật thuộc quyền sở hữu độc quyền của **Ủy ban nhân dân Xã Đắk Hà, Tỉnh Quảng Ngãi** và **Tác giả (Umnuar)**. Nghiêm cấm sao chép, trích xuất mã nguồn, chỉnh sửa, phân phối lại hoặc sử dụng thương mại khi chưa có văn bản chấp thuận chính thức.
- **An toàn thông tin dữ liệu dân cư**:
  - Tuân thủ nghiêm quy định bảo vệ dữ liệu cá nhân; mã hóa CCCD đầu cuối tại máy chủ.
  - Phân quyền chặt theo vai trò, phân hệ (`QLHK` / `QLCS`) và địa bàn thôn.
  - Nhật ký kiểm toán (`Audit Log`) ghi nhận đầy đủ người thực hiện, thời điểm và biến động dữ liệu.

## 8. ĐẦU MỐI HỖ TRỢ KỸ THUẬT & LIÊN HỆ
- **Đơn vị phụ trách**: Ban Chỉ đạo Chuyển đổi số & Văn phòng UBND Xã Đắk Hà, Tỉnh Quảng Ngãi.
- **Thường trực hỗ trợ kỹ thuật**: `baotruongminh201@gmail.com`
- **Báo cáo sự cố hoặc đề xuất tính năng**: Tạo yêu cầu tại mục [Issues trên GitHub Repository chính thức](https://github.com/Umnuar/QLHK/issues).
