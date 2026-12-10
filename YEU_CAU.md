# Yêu cầu cho lệnh `rename`

Họ tên: Ngô Thị Hoài Phương
Lớp: CNTT4

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Bổ sung lệnh `rename <số> <tên mới>` vào ứng dụng Todo để đổi tên một việc đã tồn tại, đồng thời giữ nguyên số thứ tự, trạng thái và dữ liệu của các việc khác.

Bối cảnh: Ứng dụng Todo hiện tại được triển khai trong tệp `todo.js`, hỗ trợ ba lệnh `add`, `list`, `done`. Dữ liệu công việc được lưu trong `todos.json`. Agent cần đọc `HOP_DONG.md` để hiểu hợp đồng hiện tại và chỉ bổ sung chức năng `rename`, không thay đổi hành vi của các lệnh cũ.

Ràng buộc:
- Chỉ được sửa tệp `todo.js`.
- Không cài đặt thêm gói npm.
- Không thay đổi cấu trúc hoặc cách lưu dữ liệu trong `todos.json`.
- Không làm thay đổi chức năng và kết quả của ba lệnh `add`, `list`, `done`.
- Tên mới hỗ trợ nhiều từ, kể cả khi người dùng không đặt trong dấu nháy.
- Khi đổi tên thành công, phải giữ nguyên ID và trạng thái hoàn thành của công việc.
- Khi có lỗi, chỉ in một dòng thông báo lý do, thoát với mã 1 và không thay đổi dữ liệu.

Tiêu chí hoàn thành:
- `node todo.js rename 1 "Đặt phòng họp mới"` → In `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp mới`; list hiển thị tên mới, giữ nguyên số và trạng thái.
- `node todo.js rename 2 Gửi lịch demo cho khách` → In `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; nhận đầy đủ tên mới không cần dấu nháy.
- `node todo.js rename abc "Tên mới"` → In một dòng báo số không hợp lệ, thoát mã 1 và dữ liệu không thay đổi.
- `node todo.js rename 99 "Tên mới"` → In một dòng báo số không tồn tại, thoát mã 1 và dữ liệu không thay đổi.
- `node todo.js rename 1` → In một dòng báo thiếu tên mới, thoát mã 1 và dữ liệu không thay đổi.
- `node todo.js rename 1 ""` → In một dòng báo tên mới rỗng, thoát mã 1 và dữ liệu không thay đổi.
- `node todo.js add "Việc mới"`, `node todo.js list` và `node todo.js done 1` → Ba lệnh cũ vẫn hoạt động như trước.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
