# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: Lê Hoàng Xuân Vinh
- Lớp: HN-K24-CNTT3

Mức AI: AI-0 (tự đọc, không hỏi AI). Bài này chỉ đọc và viết, không cần dựng repo.

**Trong thư mục này:** `pr-1-description.md` (việc tiệm nhờ, lời giao, lời báo của agent), `pr-1.diff` (diff của PR 1), `pr-1-files/` (ba tệp của PR 1 bản đầy đủ, mở trong trình soạn thảo để xem số dòng), `AGENTS.md` (quy ước của dự án), `main-files/src/utils/` (hàm tiện ích có sẵn trên `main`), `check-sheet.js` (công cụ kiểm hình thức phiếu).

## Phần A. Checklist năm mục

Cột "Kết luận" ghi đúng `Đạt` hoặc `Có góp ý`.
Dòng `Có góp ý`: cột "File:dòng" ghi dạng `src/routes/customers.js:24` (số dòng trong `pr-1-files/`); cột "Điều bị trái" chép câu của `AGENTS.md` hoặc của lời giao mà PR làm trái; cột "Sai gì" viết một câu.
Dòng `Đạt`: cột "Sai gì" ghi một câu vì sao đạt (ví dụ "chỉ thêm đúng route được giao"); hai cột giữa để `-`.

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Có góp ý | `src/routes/customers.js:21` | `Khách hay đọc số kiểu +84 hoặc có dấu chấm.` | Hàm chỉ bỏ dấu phân cách nhưng không đổi đầu số `+84` thành `0`, nên tìm theo cách đọc số phổ biến này có thể không ra khách. |
| Xử lý lỗi | Có góp ý | `src/routes/customers.js:28` | `không đổi lỗi thành mảng rỗng hay null` | Khi truy vấn lỗi, catch trả HTTP 200 cùng mảng rỗng, khiến lỗi bị che đi thay vì để server xử lý và trả 500. |
| Bảo mật | Có góp ý | `src/routes/customers.js:24` | `Câu SQL luôn dùng tham số ? của node:sqlite: db.prepare('SELECT ... WHERE id = ?').get(id); không nối chuỗi người gõ vào câu SQL` | Giá trị q được nối thẳng vào câu SQL nên đầu vào người dùng có thể làm thay đổi cú pháp truy vấn. |
| Trùng lặp | Có góp ý | `src/routes/customers.js:13` | `Số điện thoại chuẩn hóa bằng normalizePhone(); tiền in ra bằng vnd(); trước khi viết hàm mới, tìm trong src/utils/ xem đã có chưa` | Hàm normalizePhoneNumber tự tạo lại việc chuẩn hóa trong khi main đã có normalizePhone() ở src/utils/phone.js. |
| Quy ước | Đạt | - | - | Hàm xử lý đặt tên handleFindCustomer theo khuôn handle + động từ + danh từ và dữ liệu JSON dùng snake_case. |

## Phần B. Câu nào trong lời báo của agent cần kiểm

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| có chuẩn hóa số điện thoại (bỏ dấu cách, dấu chấm, dấu gạch) | `node scripts/try-api.js GET "/customers?q=%2B84900000103"` | Không tìm được khách theo số dạng +84 vì code chưa đổi +84 thành 0 trước khi so khớp. |
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node scripts/try-api.js GET "/customers?q=%27"` | Dấu nháy đơn có thể làm câu SQL lỗi; catch nuốt lỗi và trả 200 với mảng rỗng thay vì để server ghi log và trả 500. |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): With fixes
- Lý do (một câu): PR còn lỗi bảo mật SQL, che giấu lỗi truy vấn và chưa đáp ứng tìm số dạng +84 nên cần sửa rồi review lại trước khi merge.

## Tự kiểm trước khi nộp
- [x] Chạy `node check-sheet.js checklist-sheet.md`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mỗi dòng `Có góp ý` chỉ đúng một dòng mã, mở `pr-1-files/` thấy đúng chỗ đó.
- [x] Cột "Điều bị trái" là câu có thật trong `AGENTS.md` hoặc lời giao, không phải ý của em.
- [x] Còn mục `Bảo mật` là `Có góp ý` thì kết luận không thể là `Yes`.
