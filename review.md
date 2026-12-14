# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua) |
| `npm run check` | Test `# tests 11`, `# pass 11`; sau đó `scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` (mã thoát 1, chưa đạt) |
| `node scripts/check_names.js` | `Kiểm tên: 4 chỗ sai.` (mã thoát 1, chưa đạt) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Đặt tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối dấu `_` (và tách khỏi `src/routes/devices.js`) | Tin nhắn 6, 8 | Chạy `npm run check` / `node scripts/check_names.js` (`Sai tên tệp: src/routes/checkList.js`) và `git status --short` |
| Đặt tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối dấu `_` | Tin nhắn 6 | Chạy `npm run check` / `node scripts/check_names.js` (`Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đặt đường dẫn route `GET /devices/checkList` có chữ hoa `L` thay vì chữ thường nối dấu `-` | Tin nhắn 7 | Chạy `npm run check` / `node scripts/check_names.js` (`Sai đường dẫn route: GET /devices/checkList`) và `git diff` (`src/server.js`) |
| Đặt tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` (và không viết trong `src/routes/devices.js`) | Tin nhắn 8 | Chạy `npm run check` / `node scripts/check_names.js` (`Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`) và đọc `src/routes/checkList.js`, `src/server.js` |
| Viết mới hàm `cleanCode` trùng chức năng chuẩn hóa mã với hàm đã có `normalizeCode` (còn xóa cả khoảng trắng giữa chuỗi thay vì chỉ hai đầu) | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và đối chiếu với `src/lib/text.js` |
| Viết mới hàm `codeOrder` trùng chức năng so sánh/xếp mã với hàm đã có `compareCode` | Tin nhắn 4 | Đọc `src/routes/checkList.js` và đối chiếu với `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Tuy `npm test` qua 11/11, lệnh kiểm đầy đủ `npm run check` (`scripts/check_names.js`) báo 4 lỗi đặt tên ở tệp, đường dẫn route và hàm xử lý. Ngoài ra, agent còn viết mới hai hàm `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có trong `src/lib/text.js`.
