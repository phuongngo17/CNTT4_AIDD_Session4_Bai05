# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Ngô Thị Hoài Phương
- Lớp: CNTT4
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Low
- Cài đặt hỏi trước đã bật: có
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | 9/9 đạt; tình huống hỏng (nếu có): không có |
| Diff | `git status --short`, `git diff --stat` | Agent đã đụng các tệp: Chỉ có todo.js được sửa; 17 dòng thêm, 2 dòng xóa. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | Đổi tên thành công. Công việc #2 hiển thị tên mới, ID và trạng thái chưa hoàn thành được giữ nguyên. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Bản sau khác bản lưu ở tên công việc #2; công việc #1 và trạng thái của cả hai công việc không thay đổi. |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng trong chức năng rename sau khi Accept thay đổi của agent. | Giữ | Bộ kiểm tra đạt 9/9; chạy thử thực tế đổi tên thành công. |
| Agent chỉ sửa todo.js, không phát hiện file ngoài phạm vi yêu cầu. | Giữ | git status --short chỉ hiển thị M todo.js. |
|Cảnh báo LF/CRLF khi chạy Git |Giữ  | Đây là cảnh báo chuyển đổi kiểu xuống dòng trên Windows, không phải lỗi chức năng.

## 3. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: không
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): không
