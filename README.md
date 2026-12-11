# Session 05 - Bài 01: Màn mới không theo quyết định thiết kế

## Cấu trúc thư mục
- `app/`: Mã nguồn ứng dụng đặt phòng họp đã sửa màn **Lịch của tôi** (`src/MyBookings.jsx`, `src/styles.css`) theo đúng 5 quyết định tại `app/docs/design-decisions.md`.
- `ai-log.md`: Nhật ký giao việc và bảng đối chiếu 5 quyết định thiết kế.
- `evidence/`: Ảnh chụp màn hình trước và sau khi sửa, bao gồm cả kiểm thử từng quyết định và trạng thái không còn lịch nào.

## Đối chiếu 5 quyết định thiết kế (`app/docs/design-decisions.md`)

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table class="booking-table">`) | Thẻ (`.booking-card`) | [01-before-my-bookings.png](evidence/01-before-my-bookings.png) / [02-after-cards.png](evidence/02-after-cards.png) |
| 2 | Định dạng ngày và giờ | `2026-12-14`, `09:00 - 10:00` | `"Thứ Hai, 14/12"`, `"09:00–10:00"` | [01-before-my-bookings.png](evidence/01-before-my-bookings.png) / [02-after-cards.png](evidence/02-after-cards.png) |
| 3 | Màu chính và bo góc nút | `#1d4ed8`, bo góc `2px` | Màu `#b3121b`, bo góc `8px` | [01-before-my-bookings.png](evidence/01-before-my-bookings.png) / [02-after-cards.png](evidence/02-after-cards.png) |
| 4 | Xác nhận hủy lịch | Bấm "Hủy" xóa ngay | Xác nhận trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | [03-after-confirm-cancel.png](evidence/03-after-confirm-cancel.png) |
| 5 | Trạng thái trống | Chỉ có `"Không có dữ liệu."` | Hiện lời nhắn và nút `"Đặt phòng"` | [04-after-empty-state.png](evidence/04-after-empty-state.png), [05-after-empty-to-book-form.png](evidence/05-after-empty-to-book-form.png) |
