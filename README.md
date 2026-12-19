# Quản lí tài chính (PWA Offline v6)

Ứng dụng quản lý tài chính cá nhân song ngữ Việt–Nga, hỗ trợ song song RUB (₽) và VND (₫), chạy hoàn toàn offline.

## Cập nhật v6 (Sửa lỗi giữ giao diện cũ)
- Đổi `sw.js` sang chiến lược **Network-First** cho `index.html`: có mạng luôn tải giao diện mới nhất, mất mạng tự chuyển sang offline.
- Tự động tải lại trang khi có bản cập nhật mới và thêm nút **Tải lại bản mới nhất** trong tab **Cài đặt** (không mất dữ liệu).

## Cách đưa lên GitHub Pages
1. Giải nén file `.zip`.
2. Tải trực tiếp **tất cả các tệp** (`index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, `README.md`) vào **thư mục gốc** của kho lưu trữ GitHub (không bọc thêm thư mục con).
3. Chờ ~1 phút để GitHub Pages triển khai xong, sau đó tải lại trang.
