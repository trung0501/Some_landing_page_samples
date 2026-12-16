# CLAUDE.md

Hướng dẫn cho Claude khi làm việc trong repo này.

## Mục đích dự án

Bộ sưu tập các **landing page mẫu có tương tác**, mỗi trang một chủ đề khác nhau
(quán cà phê, SaaS, du lịch, fitness, sự kiện, bất động sản, portfolio, sản phẩm công nghệ...).
Mục tiêu: trình diễn các kiểu giao diện và tương tác đa dạng, không trang nào giống trang nào.

## Cấu trúc thư mục

```
/
├── index.html          # Trang mục lục, liên kết tới tất cả các trang trong pages/
├── pages/
│   ├── coffee-shop.html
│   ├── saas-pricing.html
│   └── ...             # Mỗi chủ đề = 1 file HTML duy nhất
├── CLAUDE.md
└── README.md
```

- Tên file: `kebab-case`, tiếng Anh, mô tả chủ đề (ví dụ `travel-vietnam.html`).
- Khi thêm trang mới: **phải cập nhật `index.html`** (thêm thẻ liên kết) và danh sách trong `README.md`.

## Quy ước kỹ thuật

- **Mỗi trang là một file HTML tự chứa**: CSS trong `<style>`, JS trong `<script>`, ngay trong file đó.
  Mở trực tiếp bằng trình duyệt (double-click) là chạy, không cần build, không cần server.
- **Không dùng framework hay bước build** (không React, Vue, Tailwind build, npm...). Chỉ HTML/CSS/JS thuần.
- Được phép dùng tài nguyên qua CDN khi thật sự cần: Google Fonts, một thư viện icon nhẹ.
  Hạn chế tối đa thư viện JS ngoài; ưu tiên tự viết.
- Ảnh: ưu tiên SVG viết tay, gradient CSS hoặc emoji. Nếu dùng ảnh ngoài, chọn nguồn miễn phí
  (ví dụ Unsplash) và luôn có `alt` cùng màu nền dự phòng để trang không vỡ khi mất mạng.
- JS dùng cú pháp hiện đại (ES2020+), `const`/`let`, không dùng biến toàn cục bừa bãi
  (gói code trong IIFE hoặc module script).
- Không có dữ liệu thật hay backend: form chỉ kiểm tra hợp lệ ở phía client rồi hiện thông báo thành công giả lập.

## Yêu cầu bắt buộc cho mỗi trang

1. **Có tương tác thật sự**, ít nhất 3 điểm tương tác có ý nghĩa với chủ đề
   (bộ lọc, máy tính, tab, giỏ hàng, slider, đếm ngược, accordion...), không chỉ là hiệu ứng hover.
2. **Responsive**: hiển thị tốt từ 360px (điện thoại) tới màn hình desktop rộng. Thiết kế mobile-first.
3. **Bản sắc thiết kế riêng**: mỗi trang có bảng màu, font chữ và bố cục riêng phù hợp chủ đề.
   Tránh giao diện "template" chung chung. Khai báo màu và khoảng cách bằng CSS custom properties trong `:root`.
4. **Khả năng truy cập (a11y)**: HTML ngữ nghĩa (`header`, `nav`, `main`, `section`, `footer`),
   điều khiển được bằng bàn phím, có trạng thái `:focus-visible`, độ tương phản màu đạt chuẩn,
   dùng `aria-*` cho các thành phần tương tác (tab, accordion, modal).
   Tôn trọng `prefers-reduced-motion`.
5. **Hiệu năng**: không tải tài nguyên nặng không cần thiết; animation dùng `transform`/`opacity`.
6. Có `<meta name="viewport">`, `<title>` và `<meta name="description">` phù hợp.
7. Có liên kết "← Về trang mục lục" dẫn về `../index.html`.

## Nội dung

- Nội dung hiển thị trên trang viết bằng **tiếng Việt** (trừ khi được yêu cầu khác).
- Thương hiệu, tên người, số liệu đều là **hư cấu**. Không giả mạo hay dùng logo, tên của công ty thật.
- Comment trong code có thể viết tiếng Việt hoặc tiếng Anh, ngắn gọn, chỉ giải thích chỗ không hiển nhiên.

## Kiểm tra trước khi hoàn thành

- Mở trang trong trình duyệt, thử từng tương tác, kiểm tra console không có lỗi.
- Thử ở chiều rộng hẹp (khoảng 375px) và rộng (khoảng 1440px).
- Thử điều hướng chỉ bằng phím Tab / Enter / Esc.
- Xác nhận liên kết từ `index.html` tới trang và ngược lại hoạt động.

## Git

- Nhánh chính: `main`. Commit message ngắn gọn, mô tả thay đổi (ví dụ `Add coffee shop landing page`).
- Mỗi trang mới nên là một commit riêng.
