# Trả lời bài N3

| Bộ chọn | Số phần tử khớp | Vì sao không dùng bộ chọn rộng hơn |
|---|---:|---|
| `h1, h2` | 4 (1 `h1`, 3 `h2`) | Chỉ tiêu đề hai cấp này cần cùng phông và màu; bộ chọn rộng hơn sẽ đổi cả chữ nội dung. |
| `.schedule > li` | 4 | Bộ chọn `li` hoặc `ul li` sẽ đổi cả các trận, danh sách giải thưởng và lưu ý. |
| `.schedule > li > ul > li` | 4 | Bộ chọn `li li` có thể đổi mục lồng nhau ở những danh sách khác; lớp `schedule` giới hạn thay đổi trong lịch. |

Các trận được đặt lại `font-weight: 400` vì chúng kế thừa độ đậm từ mốc giờ cấp trên.
