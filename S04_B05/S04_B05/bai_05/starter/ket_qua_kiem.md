# Phiếu ghi kết quả kiểm

Họ tên: Lê Quang Hào  
Lớp: CNTT1  
Ngày kiểm: 18/12/2026  
Trình duyệt và phiên bản: Chromium 143.0.7499.0

Mở tệp trực tiếp bằng `file://` trong Chromium chạy tự động. Địa chỉ sau khi gửi được đọc từ lịch sử điều hướng. Vai trò và tên các ô được đọc từ cây trợ năng của trình duyệt.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py 5`: số mục đạt trên tổng số mục | 65/65 mục đạt. |
| Trình kiểm W3C: số lỗi, số cảnh báo | 0 lỗi, 0 cảnh báo khi tải tệp lên Nu Html Checker. |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Con trỏ dừng ở ô Họ tên. Chromium báo cần điền ô này. |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Con trỏ dừng ở ô Mật khẩu. Chromium báo đã nhập 7 ký tự và cần ít nhất 8. |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | `file:///dat-mua`. Địa chỉ không chứa dữ liệu biểu mẫu. Chromium báo `ERR_FILE_NOT_FOUND`. |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | `file:///dat-mua?ho_ten=L%C3%AA+Minh+Th%C6%B0&email=minhthu%40example.com&mat_khau=maytrang26&so_dien_thoai=0912345678&so_luong=1&ngay_nhan=2026-12-05&thanh_toan=tien_mat&dich_vu=goi_qua&tinh_thanh=da_nang&ghi_chu=`. Mật khẩu thử xuất hiện trong `mat_khau=maytrang26`. Chromium báo `ERR_FILE_NOT_FOUND`. |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng. `header` → `banner`, `nav` → `navigation`, `main` → `main`, `aside` → `complementary`, `footer` → `contentinfo`. |
| Ngăn Accessibility: tên của ô mật khẩu | Name là **Mật khẩu**. |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Đọc được ở cả hai bề rộng, không cần cuộn ngang. Chiều rộng nội dung đo được lần lượt là 390 px và 1280 px. |

Một điều tôi phải sửa sau khi kiểm (nếu có): Đã đổi `method` từ `get` về `post` sau lần gửi thử thứ tư và chạy lại script.
