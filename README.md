# CNTT3 — Session 05 — Bài 02

**Màn hình:** hủy lịch trong dự án `app` (bài `ex02`)
**Nhiệm vụ:** Biến quy ước mơ hồ trong `AGENTS.md` thành quy ước kiểm được, sửa chức năng hủy lịch theo quy ước mới và chứng minh bằng dữ liệu.

## Kết quả

- Đã hủy thử một lịch và chứng minh lỗi cũ: dòng dữ liệu bị xóa khỏi bảng.
- Đã chỉ ra **6 dòng/quy tắc** trong `AGENTS.md` cũ không kiểm được hoặc còn thiếu.
- Đã viết lại `app/AGENTS.md` thành các quy ước kiểm được.
- Mở hội thoại mới, giao agent sửa chức năng hủy **mà không nhắc lại quy tắc** trong lời giao.
- Kiểm đủ **3/3 quy tắc nghiệp vụ**, có dữ liệu và ảnh chụp trong `evidence/`.

## Cấu trúc thư mục

```text
CNTT3_AIDD_Session05_Ex02/
├─ app/                       # sản phẩm đã sửa
│  ├─ AGENTS.md               # quy ước mới, kiểm được
│  ├─ server/db.js            # thêm cột cancelled_at + migration
│  ├─ server/index.js         # PATCH cancel, lọc lịch đã hủy
│  └─ src/MyBookings.jsx      # gọi đúng API hủy
├─ docs/doi-chieu-AGENTS.md   # bảng đối chiếu + kết quả 3 quy tắc
├─ evidence/                  # ảnh, output show:bookings, kết quả API
├─ ai-log.md                  # nhật ký giao việc theo mẫu
└─ README.md
```

## Chạy dự án

Cần Node.js 22.13 trở lên. Mở thư mục `app` và chạy 2 terminal:

```bash
npm install
npm run server   # API tại http://localhost:5191
npm run dev      # web tại http://localhost:5190
```

Xem dữ liệu thật trong bảng:

```bash
npm run show:bookings
```

Muốn dữ liệu về ban đầu: tắt server, xóa `app/server/data.db`, chạy lại `npm run server`.

## Tóm tắt đối chiếu

Xem đầy đủ tại [`docs/doi-chieu-AGENTS.md`](docs/doi-chieu-AGENTS.md). Các điểm chính:

| STT | Điều cần kiểm | Trước sửa | Sau sửa |
|---|---|---|---|
| 1 | Hủy lịch | `DELETE`, mất dòng dữ liệu | Còn dòng, ghi `cancelled_at` |
| 2 | Quy ước dữ liệu | "Dữ liệu phải an toàn…" chung chung | "Không dùng DELETE, chỉ UPDATE cancelled_at" |
| 3 | Quy ước API | Không nêu method/path | `PATCH /api/bookings/:id/cancel`, 200/404 |
| 4 | Quy ước giao diện | "Đồng nhất, đẹp, dễ dùng" | Thẻ, màu `#b3121b`, bo `8px`, xác nhận tại chỗ |
| 5 | Kiểm tra | "Code sạch" không đo được | Có mục 4 lệnh kiểm tra bắt buộc |
| 6 | Danh sách & đặt lại giờ | Thiếu quy tắc | Lọc `cancelled_at IS NULL`; khung giờ hủy đặt lại được |
