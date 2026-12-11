# Bàn giao: Tính năng Đổi phòng (Hội thoại 1 → Hội thoại 2)

## 1. Bối cảnh & Mục tiêu
- Phòng Mai sắp sửa máy chiếu, nhiều người cần chuyển lịch sang phòng khác mà **giữ nguyên giờ** (`date`, `startTime`, `endTime`).
- `starter-booking-app` trước đó mới chỉ có chức năng **Đổi giờ** (`/api/bookings/:id/reschedule`) và **Hủy lịch** (`/api/bookings/:id/cancel`).
- Hội thoại 1 đã dựng xong phần **giao diện (UI)** cho chức năng Đổi phòng, **chưa lưu dữ liệu**. Hội thoại 2 sẽ tiếp tục hoàn thiện phần **API backend + kết nối lưu dữ liệu + kiểm thử**.

## 2. Quy tắc nghiệp vụ bắt buộc (Mục 3)
1. **Không sửa dòng cũ**: Khi đổi phòng thành công, **đánh dấu hủy** lịch cũ (ví dụ `status = 'cancelled'`) và **tạo lịch mới** ở phòng đích với cùng `date`, `startTime`, `endTime`, `title`, `owner`.
2. **Kiểm tra trùng lịch phòng đích**: Nếu phòng đích đã có lịch hoạt động trùng khung giờ đó trong cùng ngày thì **báo lỗi** (ví dụ HTTP 409) và **giữ nguyên lịch cũ** (không hủy, không tạo mới).

## 3. Đã xong (Hội thoại 1)
- Đã kiểm tra cấu trúc `starter-booking-app/src/MyBookings.jsx` và `starter-booking-app/server/index.js` (xác nhận có `GET /api/rooms`).
- Đã cập nhật `starter-booking-app/src/MyBookings.jsx`:
  - Thêm nút **"Đổi phòng"** bên cạnh "Đổi giờ" và "Hủy lịch" trên mỗi thẻ lịch đặt.
  - Khi bấm "Đổi phòng", mở form inline hiển thị khung giờ giữ nguyên (`startTime–endTime`) và dropdown `<select>` chọn phòng mới lấy từ `GET /api/rooms` (loại trừ phòng hiện tại).
  - Nút **"Xác nhận đổi phòng"** hiện chỉ hiển thị thông báo UI (`"Giao diện đổi phòng đã sẵn sàng (chưa lưu dữ liệu ở bước này)."`), chưa gọi API lưu.
- **Đã thử**: Chạy `cd starter-booking-app && npm run build` để kiểm tra build Vite, kết quả báo `sh: vite: command not found` do chưa cài `node_modules` (`npm install`).

## 4. Việc cần làm tiếp (Hội thoại 2)
1. Cài dependencies nếu cần (`npm install` trong `starter-booking-app`).
2. Thêm endpoint backend (ví dụ `PATCH /api/bookings/:id/change-room` hoặc `POST /api/bookings/:id/change-room` trong `starter-booking-app/server/index.js` và `db.js`) thực hiện đúng 2 quy tắc nghiệp vụ ở mục 2.
3. Kết nối `handleRoomChangePreview` trong `starter-booking-app/src/MyBookings.jsx` gọi API mới, cập nhật danh sách `bookings` (bỏ lịch cũ đã hủy, thêm lịch mới) và hiển thị lỗi nếu phòng đích bị trùng.
4. Kiểm thử **trường hợp thành công** và **trường hợp trùng lịch phòng đích** kèm dữ liệu thực tế.
