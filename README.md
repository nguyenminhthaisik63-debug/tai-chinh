# Quản lí tài chính (PWA Offline v9)

Ứng dụng quản lý tài chính cá nhân song ngữ Việt–Nga, hỗ trợ song song RUB (₽) và VND (₫), chạy hoàn toàn offline và đồng bộ đa thiết bị qua GitHub Gist.

## Cập nhật v9
- **🃏 Học Flashcard & Lặp lại ngắt quãng SRS (1 · 3 · 7 · 14 · 30 · 60 · 120 ngày):** Thêm chế độ thẻ lật 3D trong tab **📚 Kiến thức** với 20 thẻ kiến thức tài chính cơ bản, lịch ôn tập 7 cấp bậc giống app Từ vựng (Nhớ tăng 1 cấp, Quên lùi 2 cấp và ôn lại ngay), lọc theo chủ đề/cấp bậc, phím tắt máy tính (`Space`, `←/1`, `→/2`, `Z`), cho phép tự thêm thẻ mới và tự động đồng bộ tiến độ qua GitHub Gist.

## Cập nhật v8
- **📚 Tab Kiến thức tài chính cơ bản:** Tích hợp công cụ tính chia ngân sách **50/30/20** (có nút lấy nhanh thu nhập tháng hiện tại), máy tính **Quỹ khẩn cấp (3–6 tháng)** & **Quy tắc 72 (lãi kép)**, kho 8 bài kiến thức nền tảng có lọc theo chủ đề và **Lộ trình 5 bước áp dụng ngay** (lưu tiến độ tự động).

## Cập nhật v7
- **⚡ Mẫu nhập nhanh 1 chạm (Quick Templates):** Ghi các khoản chi lặp lại hằng ngày (Ăn trưa, Metro, Siêu thị...) chỉ với 1 chạm, kèm thông báo **Hoàn tác** 5 giây và chế độ thêm/sửa/xóa mẫu.
- **☁️ Đồng bộ điện thoại ↔ máy tính (GitHub `ghp_`):** Đồng bộ an toàn qua Private Gist (`tai-chinh-sync-v1.json`, không xung đột app khác), tự động tìm/tạo Gist, hỗ trợ tự động đẩy/tải và nút đồng bộ nhanh trên thanh tiêu đề. Mã token chỉ lưu cục bộ trên máy.

## Cách đưa lên GitHub Pages
1. Giải nén file `.zip`.
2. Tải trực tiếp **tất cả 6 tệp** (`index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, `README.md`) vào **thư mục gốc** của kho lưu trữ GitHub.
3. Chờ ~1 phút để GitHub Pages triển khai xong, sau đó mở lại trang (hoặc bấm nút **Cập nhật ứng dụng** trong Cài đặt).
