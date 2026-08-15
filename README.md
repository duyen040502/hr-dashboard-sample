# HR Health Dashboard | Executive Analytics Suite

Báo cáo & Dashboard phân tích Sức khỏe Nhân sự tương tác cao cấp dành cho CEO, HRD và HR Manager, được xây dựng chuẩn hóa theo **HR Health Dashboard Blueprint & Functional Specification**.

## 🌟 Tính năng Nổi bật

1. **Phân tích Sức khỏe 7 Trang (7 Analytical Pages)**:
   - **01. HR Health Overview**: Trang Tổng quan dành cho CEO/HRD đánh giá nhanh toàn bộ sức khỏe tổ chức trong 15-30 giây.
   - **02. Workforce & Movement**: Phân tích biến động quy mô, cơ cấu cấp bậc, độ tuổi và thâm niên làm việc.
   - **03. Retention & Attrition**: Đi sâu phân tích tỷ lệ nghỉ việc (Turnover), lý do thôi việc (Termination Reasons) và chảy máu nhân tài.
   - **04. Employee Engagement**: Khảo sát mức độ gắn kết, xu hướng cảm xúc (Sentiment) và phân tích phản hồi.
   - **05. Performance & Compensation**: Đánh giá mối quan hệ giữa hiệu suất (Rating) và thu nhập (Base Salary/Bonus).
   - **06. People Risk & Insights**: Ma trận rủi ro nhân sự 2x2 giúp xác định các nhóm cần ưu tiên can thiệp khẩn cấp.
   - **07. Employee Detail Table**: Bảng tác nghiệp chi tiết tra cứu thông tin nhân sự kèm bộ lọc & tìm kiếm realtime.

2. **Bộ lọc Toàn cục (Global Filter Bar)**:
   - Lọc đa chiều theo **Phòng ban (Department)**, **Cấp bậc (Job Level)**, và **Trạng thái (Active / Left)**.
   - Cập nhật thời gian thực (Real-time reactivity) cho toàn bộ KPI Cards, Charts & Risk Matrix.

3. **Giao diện & Trải nghiệm Chuẩn Corporate**:
   - Tông màu **Executive Corporate Blue** sang trọng, hiện đại.
   - Thiết kế Responsive mượt mà trên cả Desktop, Tablet và Mobile.
   - Tích hợp biểu đồ tương tác sắc nét từ `Chart.js`.

---

## 🚀 Hướng dẫn Deploy lên GitHub Pages

1. **Tạo Repository mới trên GitHub**:
   - Đăng nhập GitHub và tạo repository mới (ví dụ: `hr-health-dashboard`).

2. **Push Source Code lên GitHub**:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Deploy HR Health Dashboard interactive app"
   git branch -M main
   git remote add origin https://github.com/USERNAME/hr-health-dashboard.git
   git push -u origin main
   ```

3. **Bật GitHub Pages**:
   - Vào **Settings** của Repository -> chọn mục **Pages** ở menu bên trái.
   - Tại phần **Build and deployment / Source**, chọn **Deploy from a branch**.
   - Chọn branch `main` và folder `/ (root)`, sau đó nhấn **Save**.
   - Sau 1-2 phút, GitHub sẽ cấp cho bạn một đường link công khai có dạng:
     `https://USERNAME.github.io/hr-health-dashboard/`

---

## 🛠️ Công nghệ Sử dụng

- **HTML5 & Vanilla JavaScript**: Xử lý logic dữ liệu mượt mà, không phụ thuộc framework nặng.
- **Tailwind CSS (CDN)**: Style giao diện hiện đại, tối ưu responsive.
- **Chart.js**: Vẽ biểu đồ tương tác đa dạng (Bar, Pie, Doughnut).
- **FontAwesome 6**: Hệ thống icon chuyên nghiệp.
