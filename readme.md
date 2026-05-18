# Bài tập 1: Lý thuyết tổng quan về Web Service và định dạng dữ liệu

## 1. Khái niệm Web Service

Web Service là hệ thống cho phép các ứng dụng giao tiếp và trao đổi dữ liệu với nhau thông qua mạng Internet bằng các
giao thức chuẩn như HTTP.

Web Service giúp các hệ thống viết bằng ngôn ngữ khác nhau vẫn có thể kết nối và trao đổi dữ liệu.

### Ví dụ thực tế:

- Ứng dụng thời tiết lấy dữ liệu từ API thời tiết.
- Ứng dụng mobile gọi API backend để lấy danh sách sản phẩm.
- Internet Banking kết nối với cổng thanh toán.

---

# 2. So sánh SOAP và REST

| Tiêu chí                | SOAP                    | REST              |
|-------------------------|-------------------------|-------------------|
| Giao thức truyền tải    | Chỉ dùng HTTP, SMTP,... | Chủ yếu dùng HTTP |
| Định dạng dữ liệu chính | XML                     | JSON, XML         |
| Trạng thái              | Có thể stateful         | Stateless         |
| Tính dễ triển khai      | Phức tạp hơn            | Đơn giản, dễ dùng |

---

# 3. Chuyển đổi JSON sang XML

```xml

<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyen Van A</hoten>
    <diem>[8.5, 7.0, 9.0]</diem>
</sinhvien>
```

---

# 4. Ưu điểm của JSON so với XML

- JSON ngắn gọn hơn nên giảm dung lượng truyền tải.
- JSON dễ đọc và dễ parse hơn.
- Tốc độ xử lý nhanh hơn XML.
- Phù hợp với REST API và ứng dụng web/mobile hiện đại.
