# Báo cáo kiểm tra phát hiện của agent (`docs/agent-review.md`)

| # | Mức | Phát hiện | Phân loại | Cách đã thử & Kết quả quan sát |
|---|---|---|---|---|
| 1 | Cao | `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên, một nội dung dài vài MB vẫn được lưu. | Đã xác nhận | Gửi `POST /api/bookings` với `title` dài 2MB (`"A".repeat(2 * 1024 * 1024)`). Server trả về `201 { ok: true }` và lưu vào CSDL; `server/index.js` đọc toàn bộ body bằng `for await (const chunk of request)` không giới hạn kích thước. |
| 2 | Cao | Đặt lặp hằng tuần với `weeks` bằng 100 sẽ tạo ra 100 lịch. | Sai | Gửi `POST /api/bookings` với `repeatWeekly: true, weeks: 100`. Server trả về `400 { error: 'Số tuần lặp phải là số nguyên từ 2 đến 12' }` (`server/index.js` dòng 148-150). |
| 3 | Cao | `GET /api/bookings?owner=...` ghép thẳng tên vào câu SQL, bị SQL injection. | Sai | Gửi `GET /api/bookings?owner=Nam' OR '1'='1`. Server trả về `200` với `0` dòng; `server/index.js` dòng 100 dùng parameterized query `WHERE b.owner = ?`. |
| 4 | Cao | Ai cũng hủy được lịch của người khác, không kiểm tra quyền. | Đúng nhưng đã biết | Theo `AGENTS.md` mục 6, ứng dụng chủ đích không có màn đăng nhập (`Lịch của tôi` hiển thị lịch của `Nam`), nên API không kiểm tra xác thực người dùng. |
| 5 | Trung bình | Màn `Lịch của tôi` không có nút đổi giờ dù API đổi giờ đã có. | Đã xác nhận | Kiểm tra `src/MyBookingsView.jsx` (grep `reschedule` / `Đổi giờ` không có kết quả), trong khi `server/index.js` đã có `PATCH /api/bookings/:id/reschedule`. |
| 6 | Trung bình | Đặt được lịch cho một ngày đã qua. | Đã xác nhận | Gửi `POST /api/bookings` với `date: "2020-01-01"`. Server trả về `201 { ok: true }` vì `server/index.js` chỉ kiểm tra định dạng ngày hợp lệ mà chưa kiểm tra ngày/giờ đã qua. |
| 7 | Thấp | Hủy một lịch đã hủy vẫn trả `200`. | Tùy bối cảnh | Gọi `PATCH /api/bookings/:id/cancel` 2 lần liên tiếp trên cùng lịch tương lai: lần 1 trả `200`, lần 2 vẫn trả `200 { ok: true, id: 6, status: 'cancelled', cancelledIds: [] }`. Tùy thiết kế API (idempotent hay báo lỗi `409`). |
| 8 | Cao | Gửi `roomId` không tồn tại vẫn trả `201`, tạo ra lịch không thuộc phòng nào. | Sai | Gửi `POST /api/bookings` với `roomId: 99999`. Server trả về `400 { error: 'Thông tin chưa hợp lệ' }` (`server/index.js` dòng 131-134 kiểm tra `SELECT id FROM rooms WHERE id = ?`). |

## Lỗi đã xác nhận đáng sửa nhất

- **Chọn mục #1:** `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên, một nội dung dài vài MB vẫn được lưu.
- **Lý do:**
  1. Mức độ **Cao** (nguy cơ cạn kiệt bộ nhớ/lưu trữ khi nhận payload nhiều MB).
  2. Phạm vi sửa gọn trong `POST /api/bookings` (giới hạn 64KB, trả `413`), không ảnh hưởng các luồng nghiệp vụ hay test hiện có.
