## Mục tiêu

Thêm tỷ lệ việc đã hoàn thành vào báo cáo tuần chung để chị Linh báo cáo trưởng phòng vào thứ Sáu.

## Bối cảnh

Chị Linh dán báo cáo vào bảng tính; bảng tính đang đọc các số ở các dòng `Tổng số việc`, `Đã xong` và `Quá hạn`, vì vậy giữ nguyên các dòng này. Tỷ lệ được tính bằng số việc đã xong chia cho tổng số việc, làm tròn tới số nguyên gần nhất và thêm dấu `%`. Trong dữ liệu hiện có, ngày 11/12/2026 có 1 việc đã xong trên tổng số 7 việc nên tỷ lệ là 14%. Thêm dòng `Tỷ lệ xong: 14%` ngay dưới dòng `Quá hạn` trong báo cáo tuần chung.

## Ràng buộc

Chỉ sửa `src/report.js`. Không sửa `src/app.js`, `src/tasks.js`, `src/filters.js` hoặc bất kỳ tệp nào trong `test/`; không làm thay đổi báo cáo riêng của từng người hay các dòng báo cáo hiện có.

## Tiêu chí hoàn thành

- `node src/app.js 2026-12-11`: dòng `Tỷ lệ xong: 14%` xuất hiện ngay sau dòng `Quá hạn: 4`.
- `npm test`: có `# pass 4` và `# fail 0`.
- `git status --short test/`: không in dòng nào.
