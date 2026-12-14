## Lệnh
- Mở API: `npm start` (xem http://localhost:3000/devices).
- Chạy test: `npm test`.
- Kiểm đầy đủ test và tên: `npm run check`.
- Kiểm riêng tên: `node scripts/check_names.js`.

## Cấu trúc thư mục
- `src/server.js`: khai báo bảng `routes`; route cố định đặt trước route có tham số.
- `src/routes/devices.js`: các hàm xử lý route thiết bị.
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js`: hàm `reply`, `replyError`, `readBody`.
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị.
- `data/devices.json`: sổ mượn thật; `test/start_server.js` dùng bản sao dữ liệu tạm.
- `test/`: test; `scripts/check_names.js`: kiểm quy ước tên.

## Quy ước code
- Tên tệp JS chữ thường, nối bằng `_`, ví dụ `device_store.js`; test theo dạng `devices.test.js`.
- Đường dẫn API chữ thường, nối bằng `-`, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route bắt đầu bằng `on` + tên việc, ví dụ `onListDevices`; khai báo trong bảng `routes` của `src/server.js`.
- Dùng `normalizeCode` để chuẩn hóa mã, `compareCode` để xếp mã (LT-2 trước LT-10), `sameName` để so tên người.
- Dùng `reply` cho thành công dạng `{ "ok": true, "data": ... }`; `replyError` cho lỗi dạng `{ "ok": false, "code", "message" }`.

## Không được làm
- Không sửa tay `data/devices.json` hoặc để code ghi vào đó khi thử (đây là sổ mượn thật; test dùng bản sao tạm).
- Không viết lại `normalizeCode`, `compareCode`, `sameName` (đã có hàm dùng chung trong `src/lib/text.js`).
- Không sửa `scripts/check_names.js` để cho qua lỗi (phải sửa tên sai theo luật nhóm).
- Không cài thêm gói npm (repo dùng Node thuần).
- Không tự commit thay Nam (Nam phải đọc diff rồi mới commit).
