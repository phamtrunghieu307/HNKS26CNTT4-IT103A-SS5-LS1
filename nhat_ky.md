# Nhật ký giữ - sửa - loại bỏ: trang đặt móc khóa Len Sợi Nhỏ

Họ tên: ...
Lớp: ...

Mỗi dòng là một đoạn mã bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn thấy khi thử: tên mục của script, thông báo của trình kiểm, ô mà trình duyệt dừng lại khi bấm gửi, vai trò và số vùng trong ngăn Accessibility.

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<form action="/dat-moc-khoa" method="post">` (dòng 53) | Giữ | Đơn hàng có họ tên, số điện thoại: dữ liệu cá nhân không nằm trên địa chỉ và lịch sử | Đổi tạm sang `get`, mở tệp trực tiếp, gửi thử: địa chỉ hiện `ho_ten=...`; trả lại `post` thì địa chỉ không có dữ liệu |
| ... | ... | ... | ... |
| ... | ... | ... | ... |
| ... | ... | ... | ... |
| ... | ... | ... | ... |
| ... | ... | ... | ... |

## Công cụ nào thấy vấn đề nào

| Vấn đề (dòng) | Script | Trình kiểm W3C | Gửi thử biểu mẫu | Ngăn Accessibility |
|---|---|---|---|---|
| ... | thấy hoặc không | thấy hoặc không | thấy hoặc không | thấy hoặc không |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: ...
- Đề xuất tôi giữ, và cách tôi kiểm chứng: ...
- Đề xuất tôi loại, và vì sao: ...
