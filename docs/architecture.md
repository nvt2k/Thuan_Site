# Architecture

- **Tổng quan hệ thống:** Một trang Web tĩnh phân tầng Single Page Static (thuần tuý HTML/CSS/JS không cần nodeJS/Bundle server).
- **Các module chính:**
  - `index.html` chứa:
    - CSS System: CSS Variables (`:root`), Glassmorphism Utilities (`.glass-panel`), Keyframes (`float`, `slideInUp`), Responsive Queries.
    - Layout: CSS Grid cho màn hình Desktop (Dashboard format), Stack Flow cho thiết bị Mobile.
    - Component Blocks: `.top-nav`, `.side-nav`, `.main-content`, `.bottom-stats`, `.contact-form`.
    - Script: Đoạn JS nhỏ xíu đổi thuộc tính `data-theme` của body.
- **Flow cơ bản của app:**
  - Người dùng truy cập file HTML -> Trình duyệt Render Dashboard với ảnh nhân vật tại background trung tâm, floating layer các panel.
  - Click theme-toggle -> Đổi CSS Variables Light/Dark.
