# Tiệm Nướng Nhà Ngân

Website thực đơn và đặt món cho **Tiệm Nướng Nhà Ngân**.

> Xiên que thơm phức - Đồ nướng đậm đà - Chuẩn vị Mỏ Cày, Vĩnh Long

## Triển khai GitHub Pages (2026)

1. Tạo một repository GitHub.
2. Đưa file website chính vào thư mục gốc repository và đặt tên là `index.html`.
3. Đưa file workflow này vào đúng đường dẫn:
   `.github/workflows/deploy.yml`
4. Mở **Settings → Pages** và chọn **GitHub Actions** làm Build and deployment source.
5. Push các thay đổi lên nhánh `main`. Workflow sẽ tự động triển khai website lên GitHub Pages.
6. Xem trạng thái tại tab **Actions** của repository.

## Cấu trúc repository đề xuất

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Cấu hình website

- Website là HTML/CSS/JavaScript tĩnh.
- Dữ liệu hiện được lưu trong `LocalStorage` của trình duyệt.
- Dữ liệu LocalStorage không tự đồng bộ giữa các thiết bị hoặc trình duyệt khác nhau.
- Các ảnh minh họa từ Unsplash cần kết nối Internet.
- Nếu cập nhật website, giữ nguyên cấu trúc dữ liệu và kiểm tra kỹ trước khi thay thế file `index.html`.

## Lưu ý bảo mật

Không lưu mật khẩu quản trị, khóa bí mật, thông tin ngân hàng hoặc thông tin riêng tư trong repository công khai. Mật khẩu được viết trực tiếp trong mã HTML/JavaScript phía trình duyệt không phải cơ chế bảo mật an toàn cho website công khai.

## Thông tin cửa hàng

- **Tên:** Tiệm Nướng Nhà Ngân
- **Địa chỉ:** 137 QL57, Mỏ Cày, Vĩnh Long
- **Điện thoại/Zalo:** 0346100087
- **Giờ hoạt động:** 15:00–23:00 hằng ngày

© 2026 Tiệm Nướng Nhà Ngân. Bản quyền thuộc về Hoàng Ngân.
