## Lệnh
- Chạy kiểm đầy đủ (test và kiểm tên theo quy ước): `npm run check`
- Chạy kiểm tên tệp, đường dẫn route và hàm xử lý: `node scripts/check_names.js`
- Chạy toàn bộ test: `npm test`
- Khởi động API tại cổng 3000: `npm start`
- Kiểm tra trạng thái thay đổi: `git status --short`
- Xem diff chưa commit: `git diff`

## Cấu trúc thư mục
- `src/server.js`: tạo HTTP server và khai báo bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: `readDevices` và `writeDevices` đọc ghi JSON qua biến môi trường `DEVICE_DATA`
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm trả phản hồi `reply`, `replyError` và đọc thân `readBody`
- `scripts/check_names.js`: script kiểm quy ước đặt tên của nhóm
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `test/`: chứa `test/devices.test.js`, `test/text.test.js` và `test/start_server.js`

## Quy ước code
- Tên tệp `.js` (cả mã nguồn và test): chữ thường, nối từ bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js` (không viết `deviceStore.js` hay `device-store.js`).
- Đường dẫn route: chữ thường, nối từ bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng); route cố định đặt trước route có `:code` trong `src/server.js`.
- Hàm xử lý route: đặt tên theo mẫu `on` + việc (như `onListDevices`), viết trong `src/routes/devices.js` và khai báo vào bảng `routes` của `src/server.js`.
- Xử lý mã thiết bị và tên người: gọi `normalizeCode`, `compareCode` (`LT-2` trước `LT-10`), `sameName` trong `src/lib/text.js`, không viết lại hàm mới.
- Phản hồi HTTP: dùng `reply` (`{ "ok": true, "data": ... }`) và `replyError` (`{ "ok": false, "code", "message" }`) trong `src/lib/reply.js`.

## Không được làm
- Không sửa tay `data/devices.json` hay gửi `POST` tới API đang chạy để thử: đây là sổ mượn thật của nhóm, test đã tự chép ra thư mục tạm qua `DEVICE_DATA`.
- Không sửa `scripts/check_names.js` để cho qua lỗi: đây là luật đặt tên chung của nhóm, sai tên thì sửa tên trong mã.
- Không cài thêm gói npm (`npm install`): dự án chỉ dùng Node thuần (`node:http`, `node:test`).
- Không tự chạy `git add` hoặc `git commit` thay Nam: Nam đọc diff xong mới commit.
- Không viết lại hàm trùng chức năng với `src/lib/text.js` hay `src/lib/reply.js`: tránh trùng lặp và lệch chuẩn dữ liệu.

