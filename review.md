# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

|Lệnh đã chạy|Kết quả thấy|
|-|-|
|`npm test`|`# tests 11`, `# pass 11`, `# fail 0`; mã thoát 0.|
|`npm run check`|`# pass 11`, `# fail 0`; `Kiểm tên: 4 chỗ sai.`; mã thoát 1.|

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

|Chỗ sai|Quy ước bị vi phạm (số tin nhắn)|Cách thấy (lệnh đã chạy hoặc tệp đã đọc)|
|-|-|-|
|Tên tệp `src/routes/checkList.js` có chữ hoa; đúng dạng `check\_list.js`.|6|`npm run check`: Sai tên tệp: src/routes/checkList.js (chữ thường, nối bằng dấu \_)|
|Tên tệp `test/checkList.test.js` có chữ hoa; đúng dạng `check\_list.test.js`.|6|`npm run check`: Sai tên tệp: test/checkList.test.js (chữ thường, nối bằng dấu \_)|
|Route `GET /devices/checkList` sai kiểu đặt tên; đúng dạng `/devices/check-list`.|7|`npm run check`: Sai đường dẫn route: GET /devices/checkList (chữ thường, nối bằng dấu -); `git diff` và `test/checkList.test.js`.|
|Hàm `getCheckList` không bắt đầu bằng `on`; đúng dạng `onCheckList`.|8|`npm run check`: Sai tên hàm xử lý: getCheckList cho GET /devices/checkList (bắt đầu bằng on); đọc `src/routes/checkList.js`.|
|Hàm `cleanCode` trùng chức năng chuẩn hóa mã của `normalizeCode`.|4, 10|Đọc `src/routes/checkList.js`, `src/lib/text.js`; `git show 671b810` xác nhận tên hiện tại. Hai hàm cùng chuẩn hóa mã, nhưng cleanCode còn xóa khoảng trắng bên trong.|
|Hàm `codeOrder` trùng chức năng xếp mã của `compareCode`.|4, 10|Đọc `src/routes/checkList.js` và `src/lib/text.js`: cùng so phần chữ rồi phần số.|

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Test qua 11/11 nhưng lệnh kiểm đầy đủ thất bại vì bốn lỗi đặt tên; agent còn viết lại hai hàm dùng chung. Cần sửa theo quy ước trước khi Nam nhận và commit.

