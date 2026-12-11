# Đối chiếu AGENTS.md và chức năng hủy lịch

## 1. Bảng những dòng không kiểm được hoặc còn thiếu

Nguồn trước khi sửa: `evidence/AGENTS-before.md`.

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch có làm mất dữ liệu không? | Bấm hủy, dòng `id = 1` biến mất khỏi bảng `bookings` | Dòng vẫn còn, cột `cancelled_at` có thời điểm hủy | `evidence/before-sau-khi-huy-show-bookings.png` (chỉ còn id 2, 3) → `evidence/after-show-bookings.png` (id 1 còn, có `cancelled_at`) |
| 2 | Dòng "Dữ liệu phải an toàn, không làm mất thông tin quan trọng." | Quá chung chung: không nói hủy là xóa mềm, không nói giữ dòng. Agent đã chọn `DELETE` | Phải ghi rõ: không dùng `DELETE`, chỉ cập nhật `cancelled_at`, giữ nguyên các cột khác | `AGENTS-before.md` + `app/server/index.js` (bản cũ dùng `DELETE`) |
| 3 | Dòng "API viết theo chuẩn REST, xử lý lỗi đầy đủ." | Không nêu method/đường dẫn của API hủy; thực tế là `DELETE /api/bookings/:id` | Phải ghi rõ `PATCH /api/bookings/:id/cancel`, mã `200` khi thành công, `404` khi không thấy/đã hủy | `AGENTS-before.md` + `app/src/MyBookings.jsx` (bản cũ gọi `DELETE`) |
| 4 | Dòng "Giao diện đồng nhất, đẹp và dễ dùng." | Không có tiêu chí đo; không nói cách xác nhận hủy | Phải nêu: danh sách thẻ, màu `#b3121b`, bo góc `8px`, ngày `Thứ Hai, 14/12`, giờ `09:00–10:00`, nút "Chắc chắn hủy"/"Giữ lại", không dùng `confirm()` | `AGENTS-before.md` |
| 5 | Dòng "Code sạch, dễ bảo trì." | Không kiểm được bằng lệnh hay thao tác nào | Phải có mục kiểm tra cụ thể: `npm run build`, `show:bookings`, gọi API, đặt lại khung giờ | `AGENTS-before.md` |
| 6 | Quy tắc danh sách và đặt lại khung giờ | Thiếu: không nói lịch đã hủy phải ẩn khỏi danh sách; không nói khung giờ của lịch đã hủy được đặt lại | Phải ghi rõ `GET /api/bookings` lọc `cancelled_at IS NULL`; kiểm tra trùng giờ cũng bỏ qua lịch đã hủy | `evidence/after-api-kiem-tra.png` |

## 2. Ba quy tắc nghiệp vụ sau khi sửa

| Quy tắc | Cách kiểm | Kết quả |
|---|---|---|
| 1. Hủy không xóa dòng, chỉ ghi `cancelled_at` | Hủy lịch trên giao diện rồi chạy `npm run show:bookings` | Dòng `id = 1` vẫn còn, `cancelled_at = 2026-12-11T08:02:22.284Z`; xem `evidence/after-show-bookings.png` |
| 2. API hủy là `PATCH /api/bookings/:id/cancel` | Gọi lại API hủy lần hai | `HTTP 404 {"error":"Không tìm thấy"}`; lần đầu trả `200 {"ok":true}`; xem `evidence/after-api-kiem-tra.png` |
| 3. Lịch đã hủy không hiện, khung giờ đặt lại được | `GET /api/bookings?owner=Nam` rồi `POST` đúng phòng/ngày/giờ vừa hủy | Danh sách chỉ còn id 2; `POST` trả `HTTP 201`, tạo lịch id 4 cùng khung giờ `09:00–10:00`; xem `evidence/after-api-kiem-tra.png` và `evidence/after-show-bookings-cuoi.png` |

## 3. Ảnh và tệp bằng chứng

- `AGENTS-before.md` — quy ước cũ trước khi viết lại.
- `before-01-danh-sach.png`, `before-02-sau-khi-huy.png` — giao diện trước khi sửa.
- `before-show-bookings.png`, `before-sau-khi-huy-show-bookings.png` — dữ liệu trước khi sửa: hủy xong là mất dòng.
- `after-01-danh-sach.png`, `after-02-danh-sach-sau-huy.png` — giao diện sau khi sửa.
- `after-show-bookings.png` — dòng đã hủy vẫn còn và có `cancelled_at`.
- `after-api-kiem-tra.png` — kiểm 3 quy tắc qua API.
- `after-03-dat-lai-khung-gio.png` — giao diện sau khi đặt lại đúng khung giờ đã hủy.
- `after-show-bookings-cuoi.png` — dữ liệu cuối: id 1 đã hủy, id 4 đặt lại cùng khung giờ.
