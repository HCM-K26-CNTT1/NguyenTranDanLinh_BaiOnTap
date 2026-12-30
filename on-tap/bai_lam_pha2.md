# BÀI LÀM PHA 2 – HACKATHON 01 (ĐỀ ÔN TẬP)

- **Mã đề:** Ôn tập
- **Họ tên:** Nguyễn Trần Đan Linh
- **Lớp:** CNTT1 
- **Link repository:** https://github.com/HCM-K26-CNTT1/NguyenTranDanLinh_BaiOnTap.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Chat GPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b351cc7-7a5c-83ec-8c57-ae895d95bdfa

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file cinesao/css/style.css.

- [x] Ảnh co giãn
- [x] Thẻ phim 1 / 2 / 3 mỗi hàng
- [x] Header, hero, chân trang xếp dọc dưới 768px
- [x] Sidebar dưới nội dung dưới 1024px, bên phải từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi                                                                                          | Hậu quả (ở bề rộng nào, thấy gì)                                                                                                         | Cách sửa                                                                       |
| --- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 1   | `.movie-card { flex-basis: 48%; }` trong `@media (min-width: 768px)`                                     | Ở 768px, hai thẻ phim chiếm 96% chiều rộng, cộng thêm `gap: 1.5rem` khiến tổng chiều rộng vượt quá 100%. Hai thẻ không nằm vừa một hàng. | Đổi thành `flex-basis: calc((100% - 1.5rem) / 2);`                             |
| 2   | `.movie-card { flex-basis: 33.33%; }` trong `@media (min-width: 1024px)`                                 | Ở 1024px và 1280px, ba thẻ phim cộng thêm hai khoảng cách `gap` vượt quá chiều rộng container, khiến thẻ bị xuống hàng.                  | Đổi thành `flex-basis: calc((100% - 3rem) / 3);`                               |
| 3   | `.hero-img { width: 45%; }` trong `@media (min-width: 768px)` nhưng không có chiều rộng phù hợp ở mobile | Ở màn hình 390px, ảnh hero chỉ rộng 45% container dù được xếp thành một cột, khiến ảnh quá nhỏ và không tận dụng chiều rộng màn hình.    | Thêm `width: 100%;` ở ngoài media query và giữ `width: 45%;` từ 768px trở lên. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
|---|---|---|---|---|
| 390px | 1 |351.35px| bên dưới | không|
| 768px | 2|331.78px | bên dưới| không|
| 1280px |3 |246px|bên phải | không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
