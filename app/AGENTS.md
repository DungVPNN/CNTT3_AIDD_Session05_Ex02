# Quy ước dự án

Mỗi quy ước dưới đây phải kiểm được bằng một lệnh hoặc một thao tác cụ thể. Khi báo hoàn thành, phải chạy đủ mục **4. Kiểm tra bắt buộc** và dán kết quả.

## 1. Hủy lịch (bắt buộc)

- Hủy lịch là **xóa mềm**: tuyệt đối không dùng `DELETE`, không xóa dòng khỏi bảng `bookings`.
- Khi hủy, chỉ cập nhật cột `cancelled_at` bằng thời điểm hiện tại dạng ISO 8601 (`new Date().toISOString()`); giữ nguyên `room_id`, `owner`, `title`, `date`, `start_time`, `end_time`.
- Endpoint hủy: `PATCH /api/bookings/:id/cancel`.
  - Thành công: HTTP `200`, body `{ "ok": true }`.
  - Không tìm thấy hoặc lịch đã hủy trước đó: HTTP `404`, body `{ "error": "Không tìm thấy" }`.
- Bảng `bookings` phải có cột `cancelled_at TEXT`. Nếu database đang chạy chưa có cột này, phải tự thêm bằng `ALTER TABLE` khi khởi động, không được xóa database.
- `GET /api/bookings` và `GET /api/bookings?owner=...` chỉ trả về các dòng có `cancelled_at IS NULL`; lịch đã hủy không được xuất hiện trong danh sách.
- Kiểm tra trùng giờ khi đặt phòng chỉ xét các dòng `cancelled_at IS NULL`. Khung giờ của lịch đã hủy phải đặt lại được.
- Giao diện: sau khi hủy thành công, thẻ lịch biến mất khỏi danh sách. Không dùng `window.confirm()`; xác nhận ngay trên thẻ bằng nút **"Chắc chắn hủy"** và nút **"Giữ lại"**.

## 2. Giao diện

- Ngày hiển thị dạng `Thứ Hai, 14/12`; giờ dạng `09:00–10:00`.
- Danh sách lịch hiển thị bằng thẻ, không dùng bảng.
- Màu chính `#b3121b`; nút bo góc `8px`.
- Không còn lịch: hiện lời nhắn và nút **"Đặt phòng"** hoạt động được.

## 3. API và mã nguồn

- API trả JSON; lỗi trả `{ "error": "..." }` với mã 4xx phù hợp.
- Không đưa khóa API, mật khẩu hay file cấu hình bí mật lên repository.
- Không để lại `console.log` debug trong mã gửi đi.

## 4. Kiểm tra bắt buộc

Chạy tại thư mục `app`:

1. `npm run build` — không lỗi.
2. Hủy một lịch trên giao diện, sau đó chạy `npm run show:bookings` — dòng vẫn còn và cột `cancelled_at` có giá trị.
3. `GET /api/bookings?owner=Nam` — không còn lịch vừa hủy.
4. `PATCH /api/bookings/:id/cancel` — trả `200` và `{ "ok": true }`.
5. `POST /api/bookings` với đúng phòng, ngày, giờ của lịch vừa hủy — trả `201`, tức khung giờ đã được giải phóng.
