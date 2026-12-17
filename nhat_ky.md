# Nhật ký giữ - sửa - loại bỏ: trang đặt móc khóa Len Sợi Nhỏ

Họ tên: Phạm Trung Hiếu
Lớp: CNTT4

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<form action="/dat-moc-khoa" method="post">` (dòng 50) | Giữ | Đơn hàng có họ tên, số điện thoại: dữ liệu cá nhân không nằm trên địa chỉ và lịch sử | Đổi tạm sang `get`, mở tệp trực tiếp, gửi thử: địa chỉ hiện `ho_ten=...`; trả lại `post` thì địa chỉ không có dữ liệu |
| `<div class="menu">` ... `</div>` (dòng 11–17) | Sửa | Thanh điều hướng cần dùng thẻ ngữ nghĩa `<nav>` thay vì `<div>` để trình duyệt nhận diện đúng 5 vùng | Script `khong_div_thay_vung` báo lỗi `<div class="menu">` nên dùng `<nav>`; ngăn Accessibility trước khi sửa chỉ thấy 4 vùng (thiếu `navigation`), sau khi đổi thành `<nav>` thấy đủ 5 vùng |
| `<label for="email">Email</label>` và `<input ... id="thu-dien-tu" name="email" ...>` (dòng 56–57) | Sửa | Thuộc tính `for` của nhãn phải trùng với `id` của ô nhập thì bấm vào nhãn mới nhảy vào ô và công cụ trợ năng mới đọc đúng tên ô | Script `moi_o_co_nhan` báo lỗi nhãn `for="email"` không khớp ô nào; trình kiểm W3C báo lỗi `The for attribute of the label element must refer to a non-hidden form control`; gửi thử bấm vào chữ "Email" con trỏ không vào ô; ngăn Accessibility ô textbox Email không có tên "Email". Sau khi sửa `for="thu-dien-tu"`, cả 4 nguồn đều đạt |
| `<input type="tel" id="so-dien-thoai" name="so_dien_thoai" pattern="0[0-9]{10}" ...>` (dòng 61) | Sửa | `pattern="0[0-9]{10}"` bắt buộc nhập 11 chữ số, trong khi số điện thoại Việt Nam (và placeholder `0912345678`) chỉ có 10 chữ số, khiến khách không gửi được đơn | Script và W3C đều không báo lỗi cú pháp. Khi gửi thử với số điện thoại 10 số hợp lệ (`0912345678`), trình duyệt dừng lại tại ô "Số điện thoại" và báo không khớp định dạng yêu cầu. Sau khi sửa thành `pattern="0[0-9]{9}"`, gửi thử chuyển sang trang `/dat-moc-khoa` |
| `<meta name="viewport" content="width=device-width, initial-scale=1.0">` (dòng 5) | Giữ | Đảm bảo trang hiển thị đúng tỷ lệ, chữ không bị thu nhỏ trên điện thoại của các bạn cùng lớp | Script mục `Thẻ viewport trong head` báo Đạt; mở trên DevTools chế độ 390 px đọc rõ ràng, không phải cuộn ngang |
| `<input type="radio" id="nhan-tai-lop" name="cach_nhan" value="tai_lop" required>` và `<input type="radio" id="giao-tan-noi" name="cach_nhan" value="giao_tan_noi">` (dòng 75–77) | Giữ | Hai nút radio dùng chung `name="cach_nhan"` nên khách chỉ chọn được 1 trong 2 cách nhận hàng, có `required` để không bỏ sót | Khi gửi thử, không chọn cách nhận hàng thì trình duyệt chặn và nhắc ở nhóm radio; bấm luân phiên 2 nhãn "Nhận tại lớp" và "Giao tận nơi" thì chỉ 1 nút được chọn tại một thời điểm |

## Công cụ nào thấy vấn đề nào

| Vấn đề (dòng) | Script | Trình kiểm W3C | Gửi thử biểu mẫu | Ngăn Accessibility |
|---|---|---|---|---|
| `<div class="menu">` thay cho `<nav>` (dòng 11–17) | Thấy (`khong_div_thay_vung`) | Không | Không | Thấy (chỉ có 4 vùng, thiếu `navigation`) |
| `<label for="email">` không khớp `id="thu-dien-tu"` (dòng 56–57) | Thấy (`moi_o_co_nhan`) | Thấy (lỗi thuộc tính `for`) | Thấy (bấm chữ "Email" con trỏ không vào ô) | Thấy (ô Email thiếu tên trùng chữ nhãn) |
| `pattern="0[0-9]{10}"` sai độ dài số điện thoại (dòng 61) | Không | Không | Thấy (nhập số 10 chữ số bị chặn không cho gửi) | Không |
