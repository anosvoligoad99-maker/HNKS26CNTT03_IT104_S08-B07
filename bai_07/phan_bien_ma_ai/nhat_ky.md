# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Lê Minh Quân
Lớp: HN-KS26-CNTT03

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; ... }` (`css/style.css`, 2–6) | Giữ | Đúng reset yêu cầu | `kiem_tra.py` đạt `css_reset`; Computed `border-box` |
| `body` (`css/style.css`, 8–14) | Giữ | Đúng màu, phông, `1rem`, `1.6` | Computed khớp `font-size`, `line-height`, màu |
| `.site-header` (17–26) + thiếu `padding-top` | Sửa | Fixed che đầu trang lúc mới mở | Đo chiều cao header ở Computed; soi 390/1280 px |
| `.product-list { position: relative; }` (67–69) | Loại bỏ | Sai điểm tựa neo của `.badge` | Computed `position: relative` trên `.product-list` |
| `.product-card` (72–80) | Sửa | Chuyển `relative` về thẻ, bỏ `height: 22rem` | Hình hộp/Computed `height`; soi 390/1280 px |
| `.badge` (104–115) | Giữ | Đúng vị trí, màu `#c2410c`, cỡ chữ | Computed khớp `background-color`, `color`, `font-size` |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | W3C | DevTools | 390/1280 px & cuộn |
|---|---|---|---|---|
| `.site-header` che đầu trang (17–26) | không | không | thấy | thấy |
| `.badge` neo nhầm `.product-list` (67–69, 104–115) | không | không | thấy | thấy |
| `.product-card` khóa `height: 22rem` (73) | không | không | thấy | thấy |

## Việc dùng AI

- Hỏi: Soát lỗi `index.html`/`css/style.css` và cách sửa.
- Giữ: `padding-top` theo số đo DevTools, `relative` trên thẻ, bỏ `height: 22rem` (kiểm lại bằng `kiem_tra.py`, W3C, cuộn).
- Loại: Số `px` ước lượng cho `padding-top` (phải tự đo lại).