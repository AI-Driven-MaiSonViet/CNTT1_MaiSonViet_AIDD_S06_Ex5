# Quy ước dự án device-api

## Lệnh
- `npm start` — chạy API trên cổng 3000 mặc định. Xem danh sách tại http://localhost:3000/devices.
- `npm test` — chạy các bài kiểm tra hành vi.
- `npm run check` — chạy cả test và kiểm tên. Phải qua lệnh này trước khi báo xong.

## Cấu trúc thư mục
- `src/server.js` chứa bảng `routes`. `src/routes/devices.js` chứa các hàm xử lý thiết bị.
- `src/lib/text.js` chứa `normalizeCode`, `compareCode` và `sameName` để chuẩn hóa mã, xếp mã và so tên người.
- `src/lib/reply.js` chứa `reply`, `replyError` và `readBody` để trả kết quả hoặc đọc thân JSON.
- `src/store/device_store.js` đọc và ghi sổ mượn. `test/start_server.js` tạo bản sao dữ liệu tạm cho test trong `test/`.

## Quy ước code
- Dùng tên tệp chữ thường, nối bằng dấu gạch dưới, ví dụ `device_store.js` hoặc `device_lookup.test.js`. Áp dụng cả cho tệp kiểm thử.
- Dùng đoạn đường dẫn route chữ thường, nối nhiều từ bằng dấu gạch ngang, ví dụ `/devices/device-status`. Tên tham số cũng viết thường, ví dụ `:code`.
- Đặt tên hàm xử lý bằng tiền tố `on` rồi đến động từ viết hoa chữ đầu, ví dụ `onListDevices`. Viết hàm ở `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Dùng các hàm có sẵn `normalizeCode`, `compareCode` và `sameName` từ `src/lib/text.js`. Ví dụ, `compareCode` xếp LT-2 trước LT-10.
- Dùng `reply` để trả JSON thành công dạng `{ "ok": true, "data": ... }` và `replyError` để trả lỗi dạng `{ "ok": false, "code": "...", "message": "..." }`.

## Không được làm
- Không sửa tay hay chạy thử lệnh ghi vào `data/devices.json` vì đây là sổ mượn thật. Chạy test trên bản sao tạm do `test/start_server.js` chuẩn bị.
- Không sửa `scripts/check_names.js` để cho qua lỗi. Script là chuẩn kiểm chung của nhóm, nên hãy sửa tên tệp, route hoặc hàm bị báo sai.
- Không cài thêm gói npm vì dự án dùng các mô-đun chuẩn của Node và không cần phụ thuộc ngoài.
- Không tự commit thay Nam vì Nam cần đọc diff và duyệt thay đổi trước khi commit.
