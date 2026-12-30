# Cờ Vua Bùm Bùm

Website cờ vua hoạt hình, chơi với bot và chỉnh độ khó từ 100 đến 2000 Elo. Elo trong game là mức mô phỏng độ khó, không phải xếp hạng thi đấu chính thức.

## Chạy thử

Mở `index.html` bằng trình duyệt có kết nối Internet. Bộ luật cờ vua `chess.js` được tải từ CDNJS, có CDN dự phòng từ jsDelivr. Các file giao diện, bot và ảnh hiệu ứng được lưu trực tiếp trong repository.

## Đưa lên GitHub Pages

1. Giải nén ZIP.
2. Đưa **toàn bộ nội dung bên trong thư mục** lên thư mục gốc của repository (để `index.html` nằm ngay ở root).
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, rồi nhấn **Save**.
5. Chờ GitHub Pages hoàn tất triển khai. Địa chỉ thường có dạng `https://TEN-TAI-KHOAN.github.io/TEN-REPOSITORY/`.

## Tính năng

- Chơi với bot, chọn cầm quân Trắng hoặc Đen.
- Điều chỉnh độ khó bot từ 100 đến 2000 Elo.
- Luật cờ vua: nước đi hợp lệ, nhập thành, bắt tốt qua đường, phong cấp, chiếu, chiếu hết và hòa.
- Hiển thị nước đi hợp lệ, nước đi gần nhất, lịch sử và quân đã bị bắt.
- Hiệu ứng nổ khi bắt quân, hiệu ứng khói khi phong cấp.
- Lật bàn cờ, hoàn tác và giao diện tương thích điện thoại/máy tính.

## Cấu trúc

- `index.html`: trang chính.
- `style.css`: giao diện và hiệu ứng.
- `game.js`: điều khiển ván cờ.
- `bot.js`: thuật toán chọn nước đi.
- `assets/`: ảnh quân cờ, hiệu ứng nổ và khói.

## Ghi chú

Trang tĩnh này không cần backend. Khi CDNJS không truy cập được, trang tự thử CDN jsDelivr. Vì thư viện luật cờ vua được tải từ CDN, lần mở trang cần có Internet.
