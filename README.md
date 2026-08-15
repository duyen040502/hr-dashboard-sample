# HR Health Dashboard 📊

Đây là Dashboard phân tích nhân sự tương tác (Interactive HR Analytics Dashboard) được xây dựng dành cho CEO, HR Director và HR Managers. Dựa trên bản thiết kế "HR_Health_Dashboard_Blueprint".

## 🌟 Các Tính Năng Nổi Bật

- **Interactive Analytics:** Xem trực tiếp các chỉ số KPIs quan trọng (Total Headcount, New Hires, Leavers, Turnover Rate).
- **Update Dataset Động:** Cập nhật file Excel (`Dataset.xlsx`) hoặc CSV của công ty trực tiếp ngay trên giao diện mà không cần chỉnh sửa code. Hệ thống sẽ tự động cập nhật số liệu.
- **Corporate UI Design:** Giao diện chuyên nghiệp, trẻ trung với tone màu xanh navy (`Corporate Blue`) và các thẻ trạng thái rõ ràng.
- **Xuất PDF Dễ Dàng:** Chỉ cần một click để tải báo cáo Snapshot về máy, tiện lợi cho các cuộc họp Town Hall.
- **100% Client-side:** Không cần backend server, dễ dàng public qua các nền tảng miễn phí.

## 🛠 Công Nghệ Sử Dụng

- **Giao diện:** Vue.js 3, Tailwind CSS.
- **Biểu đồ:** ApexCharts.
- **Xử lý dữ liệu Excel:** SheetJS (xlsx).
- **Xuất PDF:** html2pdf.js.

## 🚀 Hướng Dẫn Deploy (Đưa Dashboard Lên Mạng Bằng GitHub)

Để bạn và các thành viên Coreteam có thể truy cập qua link (Ví dụ: `https://ten-ban.github.io/hr-dashboard`), hãy làm theo các bước sau:

1. **Tạo Repository trên GitHub:**
   - Đăng nhập vào [GitHub](https://github.com/).
   - Tạo một Repository mới (ví dụ đặt tên là `hr-dashboard`). Đảm bảo chọn chế độ **Public**.
2. **Tải File Lên:**
   - Mở repository vừa tạo.
   - Click vào **Add file** > **Upload files**.
   - Tải 2 file `index.html` và `README.md` này lên thư mục gốc và ấn **Commit changes**.
3. **Bật GitHub Pages:**
   - Vào tab **Settings** của repository.
   - Ở menu bên trái, cuộn xuống chọn **Pages**.
   - Dưới mục **Build and deployment** > **Source**, chọn `Deploy from a branch`.
   - Ở phần **Branch**, chọn nhánh `main` (hoặc `master`) và thư mục `/root`, sau đó ấn **Save**.
4. **Trải nghiệm:**
   - Chờ khoảng 1-2 phút, GitHub sẽ cung cấp cho bạn một đường link ở ngay trên đầu trang cài đặt Pages. Bạn có thể gửi link này cho mọi người!

## 📁 Cách Cập Nhật Dữ Liệu Thực Tế

1. Mở trang Dashboard của bạn trên trình duyệt.
2. Click nút **"Tải Dataset"** (Góc trên bên phải).
3. Chọn file `Dataset.xlsx` của bạn.
4. Dashboard sẽ tự động load lại biểu đồ và các chỉ số. 
   *(Lưu ý: Để hệ thống nhận diện tốt nhất, hãy đảm bảo các cột trong file Excel có tên chuẩn như: `Status`, `DepartmentName`, `JobLevel`...)*
