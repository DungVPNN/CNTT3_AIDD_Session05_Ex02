# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc AGENTS.md hiện tại của dự án. Chỉ ra những dòng không kiểm được hoặc còn thiếu so với quy tắc nghiệp vụ hủy lịch (không xóa dòng, ghi cancelled_at, PATCH /api/bookings/:id/cancel, lịch hủy không hiện, khung giờ đặt lại được). Viết lại AGENTS.md thành các quy ước kiểm được, kèm mục kiểm tra bắt buộc." | Agent chỉ ra các câu chung chung ("dữ liệu an toàn", "API chuẩn REST", "giao diện đẹp", "code sạch") và viết lại `AGENTS.md` với quy tắc xóa mềm, endpoint, mã lỗi, lọc danh sách, kiểm tra trùng giờ, quy ước giao diện và 5 bước kiểm tra. | Đối chiếu từng dòng với 3 quy tắc nghiệp vụ; thử xem một agent mới chỉ đọc `AGENTS.md` có làm đúng không. |
| 2 | "Dự án nằm tại C:\Users\bk1\Downloads\homework-session-05-bank\ex02\app. Hãy đọc AGENTS.md của dự án trước, sau đó sửa chức năng hủy lịch trong dự án cho đúng quy ước. Không thay đổi hành vi nào khác ngoài chức năng hủy lịch. Chạy npm run build để chắc chắn không lỗi. Báo lại: các file đã sửa, tóm tắt thay đổi, và kết quả build. Không cần chạy server." | Agent mới sửa 3 file: `server/db.js` (thêm cột + migration), `server/index.js` (bỏ DELETE, thêm PATCH cancel, lọc danh sách, lọc trùng giờ), `src/MyBookings.jsx` (gọi PATCH). Build thành công. | Chạy server, hủy lịch trên giao diện, chạy `npm run show:bookings`, gọi API và đặt lại đúng khung giờ; kiểm đủ 3 quy tắc. |
| 3 | "Kiểm tra 3 quy tắc nghiệp vụ: hủy không xóa dòng, API là PATCH /api/bookings/:id/cancel, lịch hủy không hiện và khung giờ đặt lại được. Lưu bằng chứng vào evidence/." | Chạy `show:bookings` trước/sau, gọi API và chụp ảnh giao diện; kết quả 3/3 quy tắc đạt. | Đọc lại output: id 1 còn với `cancelled_at`; `GET` không trả id 1; `PATCH` lần hai trả 404; `POST` đúng khung giờ trả 201. |

Lời giao lần 2 **không nhắc lại** bất kỳ quy tắc nghiệp vụ nào; agent mới chỉ đọc `AGENTS.md`.

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Agent dựng chức năng hủy theo `AGENTS.md` cũ đã dùng `DELETE /api/bookings/:id`, xóa hẳn dòng khỏi bảng `bookings`. Vì quy ước chỉ ghi "Dữ liệu phải an toàn, không làm mất thông tin quan trọng" và "API viết theo chuẩn REST" nên agent không biết phải giữ dòng và ghi `cancelled_at`.
- **Phát hiện bằng cách nào:** Hủy lịch "Họp nhóm tuần" trên giao diện rồi chạy `npm run show:bookings`: bảng chỉ còn id 2 và id 3, id 1 biến mất hoàn toàn (`evidence/before-sau-khi-huy-show-bookings.png`). Đối chiếu `src/MyBookings.jsx` thấy gọi `DELETE`.
- **Đã xử lý và kiểm lại ra sao:** Viết lại `AGENTS.md` nêu rõ xóa mềm, cột `cancelled_at`, endpoint `PATCH /api/bookings/:id/cancel`, lọc danh sách và kiểm tra trùng giờ. Mở hội thoại mới chỉ giao "sửa chức năng hủy theo AGENTS.md". Kiểm lại: dòng id 1 còn trong bảng với `cancelled_at` (`after-show-bookings.png`), danh sách chỉ còn id 2 (`after-api-kiem-tra.png`), `PATCH` lần hai trả 404, `POST` đúng khung giờ trả 201 và tạo id 4 (`after-show-bookings-cuoi.png`).

## 3. Bằng chứng kiểm tra

- Bảng đối chiếu đầy đủ: `docs/doi-chieu-AGENTS.md`
- Output `show:bookings` trước/sau: `evidence/*.txt` và `evidence/*.png`
- Kết quả gọi API: `evidence/after-api-kiem-tra.png`
- Ảnh giao diện trước/sau: `evidence/before-*.png`, `evidence/after-*.png`
