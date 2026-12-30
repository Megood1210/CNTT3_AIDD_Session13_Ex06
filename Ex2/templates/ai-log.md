# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | “Trong `server/index.js`, hãy chỉ tách thao tác đọc toàn bộ request body thành một hàm async dùng chung cho ba endpoint đặt lịch, hủy lịch và đổi giờ. Không đổi cách parse, giá trị mặc định, validation, status code, nội dung phản hồi hoặc logic nghiệp vụ; không sửa test và không thêm tính năng. Sau đó chạy test và so sánh capture trước/sau.” | Tách `readRequestBody(request)` và thay ba vòng lặp đọc chunk bằng lời gọi hàm. | Chạy `npm test`; chạy capture before/after; chạy `git diff --no-index before.txt after.txt` và xác nhận exit code 0, không có output. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện sai lệch trong phần refactor.
- Phát hiện bằng cách nào: Đọc diff mã nguồn để xác nhận chỉ có một hàm đọc body dùng chung và ba chỗ gọi hàm; so sánh 15 phản hồi API trước/sau.
- Đã xử lý và kiểm lại ra sao: Giữ nguyên logic parse riêng từng endpoint; `npm test` đạt 27/27 và `git diff --no-index before.txt after.txt` không có output (exit code 0).

Không thấy chỗ lệch thì ghi rõ đã kiểm những gì và thấy gì.
