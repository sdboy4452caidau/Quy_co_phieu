# Quỹ cổ phiếu mô phỏng

Ứng dụng web mô phỏng quỹ đầu tư cổ phiếu bằng tiền ảo. App không kết nối ngân hàng hay sàn giao dịch và không đặt lệnh thật.

## Tính năng

- Nạp, rút quỹ, ghi cổ tức, xem lãi/lỗ và biểu đồ
- Lệnh khớp ngay, giới hạn và dừng lỗ, có bước xem lại trước khi xác nhận
- Mua định kỳ theo tuần hoặc tháng
- Danh sách theo dõi cổ phiếu, ETF và crypto (ví dụ `BTC-USD`), có ngưỡng giá
- Tự cập nhật giá mỗi 15, 30 hoặc 60 phút khi app đang mở
- Tin tức và phân tích mã bằng Claude

## Cách chạy

Toàn bộ app nằm trong `index.html`.

- **Trong Claude (artifact):** cần khai báo `db`, `user` và `sample` với `webSearch: true`.
- **Mở trực tiếp bằng trình duyệt:** dùng được phần quỹ, mua bán và nhập giá tay. Dữ liệu mất khi đóng trang; cập nhật giá và phân tích bằng Claude không hoạt động.

## Lưu ý

Giá lấy qua tìm kiếm web có thể trễ hoặc sai. Đây không phải tư vấn tài chính.
