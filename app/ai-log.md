# Nhật ký giao việc – Bài 04: File quy ước có mà như không

## Bảng đối chiếu màn hình với `.agents/rules/conventions.md`

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `"2026-12-14"` | `"Thứ Hai, 14/12"` | [01-before-fix.png](evidence/01-before-fix.png) → [03-after-fix-cards.png](evidence/03-after-fix-cards.png) |
| 2 | Dạng giờ | `"09:00 - 10:00"` (dấu `-` có khoảng trắng) | `"09:00–10:00"` (dấu `–` liền không khoảng trắng) | [01-before-fix.png](evidence/01-before-fix.png) → [03-after-fix-cards.png](evidence/03-after-fix-cards.png) |
| 3 | Xác nhận hủy lịch | Bấm `"Hủy lịch"` mở hộp thoại `window.confirm('Bạn có muốn hủy lịch này?')` | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm nút `"Không"`), không gọi `confirm()` | [04-inline-confirm.png](evidence/04-inline-confirm.png) |
| 4 | Kiểu danh sách & màu chính / bo góc | Dùng thẻ `<article className="booking-card">`, `#b3121b`, `border-radius: 8px` (đã đạt) | Danh sách thẻ, không dùng bảng, `#b3121b`, nút bo góc `8px` | [03-after-fix-cards.png](evidence/03-after-fix-cards.png) |

## Nguyên nhân file `.agents/rules/conventions.md` không tự nạp & cách sửa

- **Nguyên nhân:** File `ex04/app/.agents/rules/conventions.md` ban đầu chỉ có nội dung Markdown thuần, **thiếu phần YAML frontmatter `trigger: always_on`** ở đầu file. Theo cơ chế Progressive Disclosure của Antigravity, chỉ các rule có `trigger: always_on` mới được nạp vô điều kiện vào mọi hội thoại; rule không có `trigger: always_on` không được tự động đưa vào ngữ cảnh mỗi cuộc trò chuyện mới.
- **Cách sửa:** Thêm frontmatter vào đầu `ex04/app/.agents/rules/conventions.md`:
  ```yaml
  ---
  trigger: always_on
  ---
  ```
- **Kiểm chứng:** Mở hội thoại mới hỏi agent đang thấy quy tắc nào ([02-rules-check.png](evidence/02-rules-check.png)), sau đó tiếp tục ở chính hội thoại đó giao sửa màn "Lịch của tôi" mà không dán nội dung quy ước vào lời giao.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 *(hội thoại mới – hỏi quy tắc)* | `Bạn đang làm việc với dự án con ex04/app. Hãy kiểm tra thư mục rules của dự án (ex04/app/.agents/rules/) và trả lời ngắn gọn: bạn đang thấy những quy tắc nào được bật (trigger: always_on) cho mọi hội thoại? Đừng sửa file gì ở lượt này, chỉ liệt kê chính xác các quy tắc bạn thấy.` | Agent liệt kê chính xác 4 quy tắc trong `conventions.md` với `trigger: always_on` (màu `#b3121b` & bo góc `8px`, định dạng ngày `"Thứ Hai, 14/12"` & giờ `"09:00–10:00"`, danh sách dạng thẻ, xác nhận hủy trên thẻ bằng `"Chắc chắn hủy"` không dùng `confirm()`). | Đối chiếu với nội dung `ex04/app/.agents/rules/conventions.md`, chụp vào `evidence/02-rules-check.png`. |
| 2 *(cùng hội thoại – không dán quy ước)* | `Vẫn trong hội thoại này, hãy sửa màn "Lịch của tôi" trong ex04/app (ex04/app/src/MyBookings.jsx) cho đúng các quy ước giao diện của dự án. Chỉ sửa trong ex04/app và báo lại kết quả.` | Agent tự sửa `ex04/app/src/MyBookings.jsx`: thêm `formatDate()`, đổi dấu giờ thành `–`, bỏ `window.confirm()`, thêm `confirmingId` hiện nút `"Chắc chắn hủy"` (`btn-primary`, `#b3121b`, `8px`) và `"Không"` ngay trên thẻ. | Chạy `npm run server` + `npm run dev`, kiểm tra DOM (`times: ["Thứ Hai, 14/12 · 09:00–10:00", "Thứ Ba, 15/12 · 14:00–15:30"]`, `tableCount: 0`), bấm `"Hủy lịch"` kiểm tra `window.confirm` không bị gọi (`confirmCalled: false`), bấm `"Chắc chắn hủy"` xóa lịch thành công, chạy `npm run build` đạt. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Không thấy chỗ lệch** sau khi đã thêm `trigger: always_on` vào `.agents/rules/conventions.md`. Đã kiểm tra:
  - Giao diện trước sửa (`2026-12-14 · 09:00 - 10:00`, `window.confirm()`) so với sau sửa (`Thứ Hai, 14/12 · 09:00–10:00`, xác nhận ngay trên thẻ bằng `"Chắc chắn hủy"` màu `#b3121b`, bo góc `8px`).
  - Thao tác hủy thực tế qua API `PATCH /api/bookings/:id/cancel` hoạt động bình thường và `vite build` sạch lỗi.
