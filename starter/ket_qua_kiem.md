# Phiếu ghi kết quả kiểm

Họ tên: Không ghi nhận
Lớp: Không ghi nhận
Ngày kiểm: 17/12/2026
Trình duyệt và phiên bản: VS Code Embedded Browser (Chrome/Electron 150.0.7871.250)

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 65/65 mục đạt |
| Trình kiểm W3C: số lỗi, số cảnh báo | 0 lỗi, 0 cảnh báo |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Ô Họ tên (`ho-ten`) |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Ô Mật khẩu (`mat-khau`) |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | `file:///D:/dat-mua` |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | `file:///D:/dat-mua?ho_ten=...&mat_khau=maytrang26&...`; có, mật khẩu nằm trên thanh địa chỉ |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: banner, navigation, main, complementary, contentinfo |
| Ngăn Accessibility: tên của ô mật khẩu | Mật khẩu |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không cuộn ngang ở cả 390 px và 1280 px |

Một điều tôi phải sửa sau khi kiểm (nếu có): Không phát sinh lỗi hoặc cảnh báo; đã khôi phục `method="post"` sau khi kiểm get.
