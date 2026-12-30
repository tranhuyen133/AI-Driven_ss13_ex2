# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm và phân loại 8 phát hiện trong `docs/agent-review.md`, chạy thử từng phát hiện và lập `docs/reviews/review-report.md`, chọn 1 lỗi đã xác nhận đáng sửa nhất để sửa kèm test, sau đó đẩy lên repo GitHub. | Phân loại đủ 8 phát hiện kèm kết quả chạy thử, lập `docs/reviews/review-report.md`, chọn sửa lỗi #1 (giới hạn kích thước body `POST /api/bookings` 64KB, trả `413`), thêm test trong `tests/safety.api.test.js`. | Chạy `npm test` (28/28 pass), kiểm tra `git diff --stat` và xem `evidence/verify-findings.txt`, `evidence/test-after-fix.txt`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ban đầu agent định sửa lỗi #6 (chặn đặt lịch cho ngày đã qua trong `POST /api/bookings`).
- Phát hiện bằng cách nào: Khi chạy `npm test`, 3 test có sẵn trong `tests/booking.api.test.js` bị fail vì chúng tạo lịch quá khứ qua `POST /api/bookings` để test hủy/đổi giờ lịch đã qua.
- Đã xử lý và kiểm lại ra sao: Đã hoàn tác phần sửa #6, chuyển sang sửa lỗi #1 (giới hạn kích thước payload `POST /api/bookings`) và chạy lại `npm test` đạt 28/28 pass.
