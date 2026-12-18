**Mức giả lập mạng chậm:** Slow 4G

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
| --- | --- | :---: | --- |
| `ban-import` | Family name: Source Sans 3 ExtraLight, PostScript MerriweatherLight18pt-Bold, Font origin: Network resource **/** Family name: Source Sans 3 ExtraLight, PostScript name: SourceSans3ExtraLight-Regular, Font origin: Network resource **/** Family name: Source Sans 3 ExtraLight, PostScript name: SourceSans3ExtraLight-Regular, Font origin: Network resource | 6 | Sau: `style.css` tải xong mới gặp `@import` |
| `ban-import-sau` | Family name: Georgia, PostScript name: Georgia-Bold, Font origin: Local file **/** Family name: Arial, PostScript name: ArialMT, Font origin: Local file **/** Family name: Arial, PostScript name: Arial-ItalicMT, Font origin: Local file | 0 | Không tải: `@import` nằm sau quy tắc khác nên bị bỏ qua |
| `ban-link` | Family name: Merriweather Light 18pt, PostScript name: MerriweatherLight18pt-Bold, Font origin: Network resource **/** Family name: Source Sans 3 ExtraLight, PostScript name: SourceSans3ExtraLight-Regular, Font origin: Network resource **/** Family name: Source Sans 3 ExtraLight, PostScript name: SourceSans3ExtraLight-Regular, Font origin: Network resource | 6 | Trước, tải song song với `style.css`, có `preconnect` |
| `ban-moi-kieu` | Family name: Merriweather Light 18pt, PostScript name: Merriweather-Bold, Font origin: Network resource **/** Family name: Source Sans 3 ExtraLight, PostScript name: SourceSans3-Roman_Regular, Font origin: Network resource **/** Family name: Source Sans 3 ExtraLight, PostScript name: SourceSans3-Italic_Italic, Font origin: Network resource | 9 | Trước, song song với `style.css`, có `preconnect` |

**3. Giải thích chỗ dự đoán lệch số đo. Gửi `css/style.css` của bản `ban-import-sau` cho trình kiểm CSS, chép thông báo.**

- **Giải thích chỗ lệch:**
  - **Số tệp phông.** Google chia phông thành nhiều mảnh theo `unicode-range`, và trình duyệt chỉ tải mảnh có ký tự được dùng. Nếu chữ trên trang chỉ rơi vào một mảnh thì bạn sẽ thấy ít tệp hơn 4 hoặc 6. Đây là chỗ dễ lệch nhất.
  - **Thứ tự tải.** Ở `ban-import`, chuỗi tải nối đuôi nhau: HTML, `style.css`, CSS Google, rồi tệp phông. Dự đoán ở `ban-link` và `ban-moi-kieu` là CSS Google chạy song song với `style.css`, nên Waterfall của hai bản này ngắn hơn.
  - `ban-import` và `ban-link` gần bằng nhau (dự đoán là ban-link nhanh hơn): style.css nằm trên máy nên tải chỉ vài mili giây, chuỗi @import gần như không làm chậm thêm.

- **Trình kiểm CSS thông báo:** @import are not allowed after any valid statement other than @charset and @import.

**4. Chọn một bản cho câu lạc bộ, nêu hai lý do dựa trên số đo.**

Chọn bản: `ban-link`

Lý do
1. Nhúng bằng `link` nên CSS Google tải song song với `style.css`, không nối đuôi như `@import` ở `ban-import`. Trên 3G, Waterfall của `ban-link` sẽ ngắn hơn, nên chữ hiện sớm hơn.
2. Chỉ tải 6 tệp phông, ít hơn 9 tệp của `ban-moi-kieu`, và không phải tải Source Sans 3 nghiêng dạng biến thiên nặng. Với điện thoại 3G ở quê, ít byte hơn là lợi thế lớn.