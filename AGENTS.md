# Nina Ecom Center Demo - Agent Instructions

## 1. Project Context
Dự án này là bản demo (Proof of Concept) cho hệ thống quản trị trung tâm của **Nina Ecom Center**. 
Hệ thống được thiết kế để quản lý và tự động hóa các quy trình cốt lõi, bao gồm 3 module chính:
- **Brand Performance:** Quản lý hiệu suất của các thương hiệu trên nền tảng E-commerce (TikTok Shop, Shopee).
- **Creator Performance:** Theo dõi và đánh giá hiệu suất của mạng lưới Creators, KOLs, KOCs.
- **Booking System:** Hệ thống Kanban tự động hóa quy trình booking giữa Brand và Creator (từ lúc nhận brief đến khi duyệt video UGC/Livestream).

## 2. Tech Stack & Architecture
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Single Page Application architecture).
- **Styling:** Sử dụng CSS Variables cho theming. KHÔNG sử dụng các framework CSS phức tạp (như Tailwind, Bootstrap) trừ khi được yêu cầu cụ thể.
- **Data Visualization:** Sử dụng Chart.js (tích hợp qua CDN) cho các biểu đồ.
- **Typography:** 
  - Font chính (UI): `DM Sans`
  - Font số liệu (Metrics/Data): `DM Mono`
- **Color Palette:**
  - Primary: Xanh dương đậm (`#185FA5`)
  - Secondary: Cam nhạt (`#FFB84D`)
  - Success/Positive: Xanh lá (`#2E7D32`)
  - Background: Xám nhạt (`#F7F7F5`)
  - Surface: Trắng (`#FFFFFF`)

## 3. Rules & Constraints

### 3.1. Code Structure
- Ưu tiên cấu trúc **Single-file component** (HTML/JS/CSS chung một file) cho từng module để dễ dàng demo và chia sẻ.
- Mọi component, function và logic phức tạp phải có comment giải thích rõ ràng bằng tiếng Việt.
- Đảm bảo giao diện **Responsive** (hoạt động tốt trên cả Desktop và Mobile).

### 3.2. Mock Data Generation
- **BẮT BUỘC** tạo mock data phong phú, thực tế và mang tính địa phương (Việt Nam).
- Ví dụ tên Creator: *KOC Hà Linh, KOL Phạm Thoại, Reviewer X, Beauty Blogger Y*.
- Ví dụ tên Brand: *Mỹ Phẩm Cocoon, Thời Trang Coolmate, Đồ Gia Dụng Sunhouse*.
- Số liệu tài chính phải sử dụng đơn vị VNĐ (ví dụ: 150.000.000 VNĐ) và các chỉ số views/đơn hàng phải hợp lý với thị trường Việt Nam.

### 3.3. UI/UX Guidelines
- Sử dụng các thành phần trực quan: Cards cho số liệu tổng quan (KPIs), Badges để phân loại (ví dụ: Badge màu Xanh dương nhạt cho phiên live "Daily", màu Cam nhạt cho phiên "Mega").
- Bảng dữ liệu (Tables) cần có tính năng sort cơ bản và hover effect.
- Hệ thống Booking phải sử dụng giao diện Kanban board trực quan (kéo thả hoặc click để chuyển trạng thái).

## 4. Verification & Exit Conditions
Trước khi hoàn thành bất kỳ task nào, Agent phải đảm bảo:
1. Code có thể chạy trực tiếp trên trình duyệt (Double-click file HTML) mà không cần cài đặt server local (trừ khi có yêu cầu fetch API bên ngoài).
2. Không có bất kỳ lỗi (Error) nào xuất hiện trong Developer Console của trình duyệt.
3. Các tính năng tương tác cơ bản (Filter, Click xem chi tiết, Chuyển tab) phải hoạt động trơn tru với mock data.
4. Giao diện không bị vỡ layout ở kích thước màn hình 375px (Mobile) và 1440px (Desktop).
