# Bài ex06 – Refactor đọc request body

## 1. Kết quả trước khi đổi

- `npm test`: 27 test, 27 pass, 0 fail.
- `node scripts/capture-responses.js before.txt`: ghi nhận 15 phản hồi API.

## 2. Thay đổi đã thực hiện

Trong `server/index.js`, thêm hàm dùng chung `readRequestBody(request)` để gom các chunk của request thành chuỗi raw. Ba đường đặt lịch, hủy lịch và đổi giờ đều gọi hàm này.

Chỉ hợp nhất thao tác đọc body. Việc parse và xử lý body vẫn nằm tại từng endpoint để giữ nguyên khác biệt:

- Đặt lịch: `JSON.parse(raw) || {}`; body trống hoặc JSON sai cú pháp trả 400 `Dữ liệu không hợp lệ`, JSON `null` tiếp tục thành `{}` và trả lỗi validation `Thông tin chưa hợp lệ`.
- Hủy lịch: body trống mặc định `scope = 'single'`; JSON `null` không đặt scope `following` nên vẫn xử lý như `single`; JSON sai cú pháp trả 400.
- Đổi giờ: body trống hoặc JSON `null` thành `{}` và trả 400 `Giờ kết thúc phải sau giờ bắt đầu`; JSON sai cú pháp trả 400 `Dữ liệu không hợp lệ`.

Không sửa test, không thêm tính năng và không thay đổi quy tắc nghiệp vụ.

## 3. Kết quả sau khi đổi

- `npm test`: 27 test, 27 pass, 0 fail.
- `node scripts/capture-responses.js after.txt`: ghi nhận 15 phản hồi API.
- `git diff --no-index before.txt after.txt`: không có output, exit code 0. Hai tệp giống nhau byte-for-byte.

## 4. Commit

`refactor: share request body reading across booking routes`

Commit chỉ chứa thay đổi `server/index.js`. Gói tài nguyên ban đầu không có thư mục `.git`; repository Git được khởi tạo khi thực hiện bài này, vì vậy lịch sử commit trong gói bắt đầu từ snapshot ban đầu của tài nguyên.
