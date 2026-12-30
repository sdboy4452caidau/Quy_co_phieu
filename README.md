# Quỹ cổ phiếu mô phỏng

Ứng dụng web mô phỏng quỹ đầu tư cổ phiếu bằng tiền ảo. App không kết nối ngân hàng hay sàn giao dịch và không đặt lệnh thật.

## Tính năng

- Giao diện tiếng Việt và tiếng Anh, chọn ở góc trên bên phải
- Nạp, rút quỹ, ghi cổ tức, xem lãi/lỗ và biểu đồ
- Lệnh khớp ngay, giới hạn và dừng lỗ, có bước xem lại trước khi xác nhận
- Mua định kỳ theo tuần hoặc tháng
- Gợi ý mã khi gõ, tìm theo mã hoặc tên công ty (hơn 11.000 cổ phiếu, ETF và crypto)
- Danh sách theo dõi cổ phiếu, ETF và crypto (ví dụ `BTC-USD`), có ngưỡng giá
- Tự cập nhật giá mỗi 15, 30 hoặc 60 phút khi app đang mở
- Tin tức và phân tích mã bằng Claude

## Cách chạy

App nằm trong `index.html`; danh sách mã nằm trong `symbols.csv` (cùng thư mục).

- **Trong Claude (artifact):** cần khai báo `db`, `user` và `sample` với `webSearch: true`.
- **Bản web (GitHub Pages hoặc mở trực tiếp):** dữ liệu lưu trong trình duyệt của từng người (`localStorage`), không đồng bộ giữa các thiết bị. Giá nhập tay; tự cập nhật giá, tin tức và phân tích chỉ có trong Claude.

## Nguồn danh sách mã

`symbols.csv` tạo ngày 30/12/2026 từ [nasdaq-listings](https://github.com/datasets/nasdaq-listings) và [nyse-other-listings](https://github.com/datasets/nyse-other-listings) (PDDL, dữ liệu gốc của Nasdaq), xếp theo vốn hóa từ [US-Stock-Symbols](https://github.com/rreichel3/US-Stock-Symbols). Danh sách không tự cập nhật.

## Lưu ý

Giá lấy qua tìm kiếm web có thể trễ hoặc sai. Đây không phải tư vấn tài chính.
