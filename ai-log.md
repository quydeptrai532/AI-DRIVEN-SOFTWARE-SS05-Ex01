# Nhật ký giao việc — Session 05 Bài 01

## Bảng đối chiếu 5 quyết định thiết kế (`app/docs/design-decisions.md`)

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là (theo `docs/design-decisions.md`) | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table class="booking-table">`) | Thẻ (`.booking-list` và `<article class="booking-card">`) | Trước: [01-before-my-bookings.png](evidence/01-before-my-bookings.png)<br>Sau: [02-after-cards.png](evidence/02-after-cards.png) |
| 2 | Định dạng ngày và giờ | Ngày ISO `2026-12-14`, giờ `09:00 - 10:00` (dấu gạch nối có khoảng trắng) | Ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"` (en-dash `–`, không khoảng trắng) | Trước: [01-before-my-bookings.png](evidence/01-before-my-bookings.png)<br>Sau: [02-after-cards.png](evidence/02-after-cards.png) |
| 3 | Màu chính và bo góc nút | Nút "Hủy" (`.btn-cancel`) màu xanh `#1d4ed8`, bo góc `2px` | Màu chính `#b3121b`, nút bo góc `8px` (`.btn-primary`) | Trước: [01-before-my-bookings.png](evidence/01-before-my-bookings.png)<br>Sau: [02-after-cards.png](evidence/02-after-cards.png) |
| 4 | Xác nhận hủy lịch | Bấm "Hủy" là gọi API hủy ngay, dễ bấm nhầm mất lịch | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm nút `"Giữ lại"`), không dùng `confirm()` | Sau: [03-after-confirm-cancel.png](evidence/03-after-confirm-cancel.png) |
| 5 | Trạng thái không có lịch | Chỉ hiện `<p>Không có dữ liệu.</p>`, không có nút đặt phòng | Hiện lời nhắn `"Bạn chưa có lịch đặt phòng nào."` và nút `"Đặt phòng"` | Sau: [04-after-empty-state.png](evidence/04-after-empty-state.png), [05-after-empty-to-book-form.png](evidence/05-after-empty-to-book-form.png) |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Chạy dự án `ex01/app`, mở màn "Lịch của tôi", đối chiếu đủ 5 quyết định trong `docs/design-decisions.md` và chụp ảnh trước khi sửa. Sau đó sửa `src/MyBookings.jsx` và `src/styles.css` theo đúng 5 quyết định trong `docs/design-decisions.md`, build sạch, bấm thử từng quyết định (bao gồm giữ lại, hủy hết lịch để kiểm tra trạng thái trống và nút "Đặt phòng"), rồi chụp ảnh vào `evidence/`. | Agent đã chụp ảnh hiện trạng trước sửa, cập nhật `src/MyBookings.jsx` (format ngày/giờ, render thẻ `.booking-card`, xác nhận hủy trực tiếp trên thẻ với nút `"Chắc chắn hủy"` và `"Giữ lại"`, trạng thái trống `.empty-state` kèm nút `"Đặt phòng"`), gỡ `.booking-table` và `.btn-cancel` trong `src/styles.css`, chạy `npm run build` thành công và chụp đầy đủ ảnh kiểm thử sau sửa. | Mở `http://localhost:5190/` kiểm tra trực tiếp trên trình duyệt: đối chiếu từng thẻ (`Thứ Hai, 14/12 · 09:00–10:00`, `Thứ Ba, 15/12 · 14:00–15:30`), kiểm tra nút `#b3121b` bo góc `8px`, bấm `"Hủy"` (không bật `confirm()`), bấm `"Giữ lại"`, bấm `"Chắc chắn hủy"` toàn bộ lịch để xác nhận lời nhắn trống và bấm nút `"Đặt phòng"` chuyển sang form đặt phòng. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở bản dựng ban đầu trước khi sửa (`ex01/app`), màn "Lịch của tôi" vi phạm cả 5 quyết định trong `docs/design-decisions.md` (dùng bảng thay vì thẻ, hiển thị ngày `YYYY-MM-DD` và giờ dùng dấu `-`, nút `.btn-cancel` màu `#1d4ed8` bo góc `2px`, bấm "Hủy" là xóa ngay không có xác nhận `"Chắc chắn hủy"`, và khi trống chỉ hiện `"Không có dữ liệu."` thiếu nút `"Đặt phòng"`). Sau khi giao agent sửa theo `docs/design-decisions.md`, không còn chỗ lệch nào so với 5 quyết định đã ghi.
- Phát hiện bằng cách nào: Chạy ứng dụng (`npm run server` và `npm run dev`), mở màn "Lịch của tôi" tại `http://localhost:5190`, đối chiếu DOM, CSS và hành vi từng nút với 5 mục trong `app/docs/design-decisions.md`.
- Đã xử lý và kiểm lại ra sao: Đã sửa `app/src/MyBookings.jsx` và `app/src/styles.css`, kiểm tra `npm run build` sạch, và kiểm thử lại trực tiếp toàn bộ luồng trên trình duyệt (danh sách thẻ, nút hủy màu `#b3121b` bo góc `8px`, bấm `"Hủy"` -> `"Giữ lại"`, bấm `"Hủy"` -> `"Chắc chắn hủy"`, trạng thái trống khi không còn lịch và bấm `"Đặt phòng"` sang màn đặt phòng), lưu toàn bộ ảnh đối chiếu trong `evidence/`.
