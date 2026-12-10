# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: Hồ Hiểu Thanh
Lớp: CNTT2

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent phải đoán `count` cần đếm tổng số việc hay chỉ số việc chưa xong. |
| Bối cảnh | Chưa đạt | Agent phải đoán các lệnh hiện có, tệp chính, nơi lưu dữ liệu và cách nhận biết việc đã xong. |
| Ràng buộc | Chưa đạt | Agent phải đoán được sửa tệp nào, có được cài gói ngoài hay thay đổi dữ liệu và hành vi các lệnh cũ không. |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán cần chạy lệnh nào và đầu ra nào chứng minh tính năng đạt yêu cầu. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào app Todo để in số việc chưa xong theo mẫu `Còn <số> việc chưa xong.`
Bối cảnh: App chạy bằng `node todo.js <lệnh>` trong terminal với Node 22; tệp chính là `todo.js`, dữ liệu ở `todos.json` cùng thư mục, và các lệnh hiện có là `add`, `list`, `done`. Lệnh `list` đánh dấu việc chưa xong bằng `[ ]` và việc đã xong bằng `[x]`.
Ràng buộc: Chỉ sửa `todo.js`; chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Lệnh `count` chỉ đọc, không được ghi đè `todos.json`; giữ nguyên cách lưu dữ liệu và hành vi của ba lệnh `add`, `list`, `done`.
Tiêu chí hoàn thành:
- Khi dữ liệu có 3 việc chưa xong, chạy `node todo.js count` in đúng `Còn 3 việc chưa xong.`.
- Khi `todos.json` chưa có việc nào, chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.`.
- Khi mọi việc trong `todos.json` đã xong, chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.`.
- Khi dữ liệu có 2 việc chưa xong và 1 việc đã xong, chạy `node todo.js count` in đúng `Còn 2 việc chưa xong.` và nội dung `todos.json` không đổi.
- Chạy `node todo.js list` với việc #1 chưa xong tên `Đặt phòng họp` in đúng `#1 [ ] Đặt phòng họp`, giữ nguyên định dạng của lệnh cũ.
```

## Tự kiểm trước khi nộp

- [x] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Có đủ bốn nhãn, đúng thứ tự.
- [x] Mục tiêu chỉ nói một việc.
- [x] Ràng buộc nói rõ cái gì không được đụng tới.
- [x] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
