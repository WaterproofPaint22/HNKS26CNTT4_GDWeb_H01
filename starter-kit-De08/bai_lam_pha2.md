# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tranggiay/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 2 / 3 / 5 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì)                                                                                                                                                                                  | Cách sửa                                                              |
| ---- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| 1    | 3, 4                | Ở mọi bề rộng: chiều cao cảu ảnh là cố định và bề rộng cố định 100% nên khi thu nhỏ trang thì sẽ dẫn tới ảnh bị sai tỉ lệ, đòng thời bề rộng 100% khiến ảnh nhỏ hơn trang chứa nó. | Đổi 2 dòng thành:<br />`max-width: 100%`<br />`height: auto`    |
| 2    | 12                  | min-width thiếu đơn vị px dẫn tới cú pháp bị bỏ qua                                                                                                                                                             | thêm đơn vị `px` sau số 768.                                     |
| 3    | 25                  | nếu `flex-basis` là 20% thì tổng chiều rộng 5 thẻ cộng thêm phần `gap`sẽ lớn hơn chiều rộng thẻ, dẫn tới thẻ bị xuống dòng.                                                                     | Giảm giá trị của `flex-basis` xuống (có thể là 18% hoặc 16%) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
| --------- | -------------------------- | ---------------------------------- | ---------------------------- |
| 390px     |                            |                                    |                              |
| 768px     |                            |                                    |                              |
| 1280px    |                            |                                    |                              |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
