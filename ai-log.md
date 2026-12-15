# Nhật ký giao việc — S07 Bài 05: Báo "đạt" mà chưa kiểm

## 1. Phân tích báo cáo ban đầu (`docs/agent-report.md`)

`docs/agent-report.md` ghi cả 5 tiêu chí đều Đạt, nhưng phần "Cách đã kiểm" chỉ ghi `npm run build thành công; gọi thử đổi sang một phòng trống`. Do đó **4 tiêu chí (2, 3, 4, 5) chưa hề được kiểm thật** trên dữ liệu và API.

## 2. Tự kiểm 5 tiêu chí theo `docs/specs/change-room.md` (trước và sau khi sửa)

| Tiêu chí | Dữ liệu chuẩn bị | Thao tác | Thấy gì (trước khi sửa) | Thấy gì (sau khi sửa) | Đạt? |
|---|---|---|---|---|---|
| 1 | Dữ liệu ban đầu (`Họp nhóm tuần` ở Phòng Sen) | Đổi sang `Phòng Trúc` ở ô `"Đổi phòng"` | Thẻ hiện `Phòng Trúc` | `PATCH /api/bookings/1/move` trả `200 OK`, thẻ hiện `Phòng Trúc` (`evidence/ex05-change-room.png`) | Đạt |
| 2 | Phòng Trúc có lịch chưa hủy `13:30–14:30`; tạo lịch ở Phòng Sen cùng giờ `13:30–14:30` | Gọi `PATCH /api/bookings/:id/move` sang `roomId: 2` | Trả `409` | Trả `409 { error: 'Phòng mới đã có người đặt trong giờ này' }`, lịch cũ giữ nguyên | Đạt |
| 3 | Phòng Mai có lịch **đã hủy** `09:00–10:00` ngày `2026-12-14` | Đổi `"Họp nhóm tuần"` sang `Phòng Mai` (`roomId: 3`) | **Chưa đạt:** trả `409` vì câu SQL kiểm tra trùng thiếu `AND cancelled_at IS NULL` | Trả `200 OK`, đổi sang `Phòng Mai` thành công | Đạt |
| 4 | Thực hiện 1 lần đổi `"Họp nhóm tuần"` từ Phòng Sen sang Phòng Trúc | Chạy `npm run show:bookings` kiểm tra bảng `bookings` | **Chưa đạt:** chỉ `UPDATE room_id` trực tiếp, mất dòng cũ (`cancelled_at` vẫn `null`) | Còn dòng `id: 1` (`room_id: 1`, `cancelled_at: '2026-12-15T07:17:20.271Z'`) và dòng mới `id: 4` (`room_id: 2`, `cancelled_at: null`) | Đạt |
| 5 | Phòng Trúc có lịch `13:30–14:30`; tạo lịch Phòng Sen `14:30–15:30` | Gọi `PATCH /api/bookings/:id/move` sang `roomId: 2` | Trả `200` | Trả `200 OK`, đổi sang `Phòng Trúc` thành công | Đạt |

## 3. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Sửa `PATCH /api/bookings/:id/move` trong `server/index.js` theo đúng `docs/specs/change-room.md` và `AGENTS.md`: kiểm tra trùng giờ phải thêm `AND cancelled_at IS NULL`, và khi đổi phòng phải hủy mềm dòng cũ (`cancelled_at`) rồi tạo dòng mới trong transaction. Sau khi sửa, chạy `npm run build`, thử đủ 5 tiêu chí và kiểm tra bằng `npm run show:bookings`. | Cập nhật `server/index.js` thêm `AND cancelled_at IS NULL` vào truy vấn `clash` và bọc `UPDATE cancelled_at` + `INSERT` dòng mới trong `BEGIN`/`COMMIT`. | Chạy `npm run build`, kiểm API đủ 5 tiêu chí (2, 3, 5 qua `node`; 1, 4 qua trình duyệt + `npm run show:bookings`) và lưu `evidence/ex05-change-room.png`. |

## 4. Quyết định đã chốt & Một chỗ agent làm lệch

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Báo cáo agent ghi 5/5 đạt nhưng thiếu bằng chứng | Tự kiểm đủ 5 tiêu chí trên API và `npm run show:bookings` | Phát hiện ngay 2 lỗi nghiêm trọng ở tiêu chí 3 và tiêu chí 4 mà bản đầu bỏ sót |

- Lệch gì: Bản đầu tiên trong `ex05/app/server/index.js` bỏ sót `AND cancelled_at IS NULL` khi kiểm tra trùng giờ đổi phòng và dùng `UPDATE room_id` làm mất lịch sử phòng cũ.
- Phát hiện bằng cách nào: Tự dựng dữ liệu và kiểm thử đủ 5 tiêu chí của `docs/specs/change-room.md` kèm `npm run show:bookings`.
- Đã xử lý và kiểm lại ra sao: Đã sửa `server/index.js`, chạy `npm run build` sạch và kiểm tra lại cả 5/5 tiêu chí đều đạt.
