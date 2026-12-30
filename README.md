# Vivu E-Bike · App vận hành (điện thoại)

App nội bộ cho quản lý Vivu E-Bike, cài được lên điện thoại (PWA).

- Dữ liệu nằm trong Google Sheet **VivuEbike**, đọc / ghi qua Apps Script gắn với Sheet đó.
- Đăng nhập bằng Google. Chỉ chủ Sheet và người được chia sẻ quyền **Sửa** Sheet mới dùng được.
- Kho này chỉ có code giao diện. Không có dữ liệu khách, mật khẩu hay khoá bí mật.
- `config.js` chứa địa chỉ Apps Script và OAuth Client ID. Đây là thông tin công khai, không phải mật khẩu.

Các file được tạo tự động từ `ops-app.html` (dự án Vivu V2) bằng `pwa-src/build_pwa.py`. Đừng sửa tay `index.html`.
