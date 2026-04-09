# Memory

- **Vision dự án:** Xây dựng trang Personal Portfolio ấn tượng cho Nguyễn Văn Thuận mang phong cách Anime/Cyber kết hợp Glassmorphism. Trang web gói gọn trong 1 file HTML, dùng làm hồ sơ giới thiệu cá nhân chuyên nghiệp.
- **Core feature:** 
  - Giao diện 100% Glassmorphism (làm mờ, viền bo tròn, shadow).
  - Tích hợp chuẩn Dark Mode / Light Mode toggle.
  - Animations tạo chiều sâu, lơ lửng cho card và nhân vật.
  - Form liên hệ ảo (UI only).
  - Thanh Navigation với hiệu ứng hover cực mượt.
- **Các quyết định quan trọng:**
  - Viết mọi thứ trong 1 file `index.html` duy nhất (HTML, CSS và JS) để tối ưu tính cơ động, dễ chạy ở bất kỳ đâu không cần server.
  - Sử dụng Phosphor Icons và Google Fonts (Inter + Orbitron).
- **Constraint cần nhớ lâu dài:**
  - Layout luôn phải Responsive, tối ưu Stack (dọc) trên thiết bị mobile.
  - Không phá vỡ cấu trúc Glassmorphism. Maintain các CSS variables (primary color: #FFD54F) tại `:root`.
