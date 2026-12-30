# Quỹ cổ phiếu mô phỏng

Ứng dụng web mô phỏng quỹ đầu tư cổ phiếu bằng tiền ảo. App không kết nối ngân hàng hay sàn giao dịch và không đặt lệnh thật.

## Tính năng

- Giao diện tiếng Việt và tiếng Anh, chọn ở góc trên bên phải
- Nạp, rút quỹ, ghi cổ tức, xem lãi/lỗ và biểu đồ
- Lệnh khớp ngay, giới hạn và dừng lỗ, có bước xem lại trước khi xác nhận
- Mua định kỳ theo tuần hoặc tháng
- Danh sách theo dõi cổ phiếu, ETF và crypto (ví dụ `BTC-USD`), có ngưỡng giá
- Tự cập nhật giá mỗi 15, 30 hoặc 60 phút khi app đang mở
- Tin tức và phân tích mã bằng Claude

## Cách chạy

Toàn bộ app nằm trong `index.html`.

- **Trong Claude (artifact):** cần khai báo `db`, `user` và `sample` với `webSearch: true`.
- **Bản web (GitHub Pages hoặc mở trực tiếp):** dữ liệu lưu trong trình duyệt của từng người (`localStorage`), không đồng bộ giữa các thiết bị. Giá nhập tay; tự cập nhật giá, tin tức và phân tích chỉ có trong Claude.

## Lưu ý

Giá lấy qua tìm kiếm web có thể trễ hoặc sai. Đây không phải tư vấn tài chính.
