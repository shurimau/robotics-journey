# Week 2 · Day 1 — Quiz: Linear algebra (3Blue1Brown, episodes 1–4)

- **Ngày làm:** 2026-12-21
- **Mục đích:** kiểm tra sau khi xem Essence of Linear Algebra tập 1–4 (vector; tổ hợp tuyến tính, span, cơ sở; phép biến đổi tuyến tính và ma trận; nhân ma trận là ghép phép biến đổi). Làm không tra cứu.
- **Điểm:** 5,8/8 (73%). Bài baseline 14/12, phần đại số tuyến tính + phép quay: 1,33/10 (13%).
- **Mức tự tin:** C = chắc, Đ = đoán, K = không biết

## Kết quả theo mảng

| Mảng | Câu | Điểm | Nhận xét |
|---|---|---|---|
| Vector, span, cơ sở | Q1–Q2 | 2/2 | Vững, dùng đúng thuật ngữ *linearly dependent* |
| Ý nghĩa ma trận | Q3 | 1/1 | Hiểu đúng: cột = nơi î, ĵ đến |
| Viết và áp ma trận | Q4–Q6 | 2/3 | Q4 viết cột thành hàng (ra ma trận quay theo chiều kim đồng hồ); Q6 nói ĵ "xoay" trong khi nó trượt và dài ra |
| Ghép phép biến đổi | Q7 | 0,4/1 | Chọn đúng S·R nhưng lý do sai, chưa tính |
| Liên hệ robotics | Q8 | 0,4/1 | Có ý "đi qua gốc tọa độ" nhưng chưa nói ra điểm mấu chốt |

## Phát hiện chính

Hiểu ý nghĩa hình học đã tốt và tăng rất mạnh so với baseline: lỗi nhân từng phần tử (A2) đã hết, phép quay tính ra kết quả đúng. Lỗi còn lại là **viết ký hiệu**: ở Q4 nghĩ theo cột nhưng viết theo hàng, nên ma trận viết ra là phép quay ngược hướng, trong khi Q5 lại đọc hàng đúng. Q4, Q6, Q7 đều ghi C nhưng có lỗi: tự tin cao hơn mức chính xác.

## Đề, bài làm và đáp án

Quy ước: `[[a, b], [c, d]]` = hàng 1 là a b, hàng 2 là c d.

**Q1.** Vector (3, −2) theo î, ĵ nghĩa là gì? Nhân 2 và −0,5 thì vector thay đổi thế nào?
- Bài làm: 3î − 2ĵ, sang phải 3 và xuống 2. Nhân 2 thì dài gấp đôi, giữ hướng. Nhân −0,5 thì ngắn một nửa, ngược hướng (C)
- Điểm: 1/1

**Q2.** (a) span của (1, 2) và (2, 4); (b) span của (1, 0) và (1, 1); (c) vì sao khác, thuật ngữ cho (a)?
- Bài làm: (a) đường thẳng; (b) mặt phẳng; (c) (a) cùng phương còn (b) thì không; linearly dependent (C)
- Điểm: 1/1
- Đáp án: (b) là **cả mặt phẳng 2D**. (2, 4) = 2·(1, 2) nên thêm nó vào không mở rộng span: *linearly dependent*. (1, 0) và (1, 1) *linearly independent* và là một **cơ sở (basis)** của 2D.

**Q3.** Hai cột của ma trận 2×2 cho biết gì? Hai điều kiện để phép biến đổi là tuyến tính?
- Bài làm: hai cột cho biết các vector cơ sở biến thành vector nào. Thỏa tính cộng và tính nhân (C)
- Điểm: 1/1
- Đáp án: cột 1 = nơi î đến, cột 2 = nơi ĵ đến. Điều kiện: L(v + w) = L(v) + L(w) và L(c·v) = c·L(v). Nhìn bằng hình: đường thẳng vẫn thẳng, lưới vẫn song song và cách đều, **gốc tọa độ đứng yên**.

**Q4.** Ma trận quay 90° ngược chiều kim đồng hồ; quay (1, 0) và (2, 1).
- Bài làm: `[[0, 1], [-1, 0]]`; (0, 1) và (−1, 2) (C)
- Điểm: 0,5/1
- Đáp án: î → (0, 1), ĵ → (−1, 0). Đặt hai vector này **thành cột**: `R = [[0, -1], [1, 0]]`. Kết quả (0, 1) và (−1, 2) là đúng. Ma trận trong bài làm là R chuyển vị: đem nhân thật thì (1, 0) → (0, −1), tức quay theo chiều kim đồng hồ. Công thức tổng quát `[[cos θ, -sin θ], [sin θ, cos θ]]`: dấu trừ ở **hàng 1, cột 2**.

**Q5.** Tính `[[1, 2], [3, 4]] · (1, 1)` theo cách "x·cột 1 + y·cột 2".
- Bài làm: (1·1 + 2·1, 3·1 + 4·1) = (3, 7) (C)
- Điểm: 0,75/1
- Đáp án: 1·(1, 3) + 1·(2, 4) = (3, 7). Kết quả đúng và nhân hàng × cột đúng (lỗi A2 của baseline đã hết), nhưng chưa dùng cách theo cột mà đề yêu cầu.

**Q6.** Shear `S = [[1, 1], [0, 1]]`: î, ĵ đi đâu? Hình vuông đơn vị thành gì?
- Bài làm: î giữ nguyên, ĵ xoay 45° theo chiều kim đồng hồ. Hình bình hành (C)
- Điểm: 0,75/1
- Đáp án: î → (1, 0), ĵ → (1, 1). ĵ **trượt** sang phải, độ dài tăng từ 1 lên √2, nên không phải phép quay. Hình vuông thành hình bình hành có đáy và chiều cao giữ nguyên.

**Q7.** (a) Quay R trước, shear S sau: ma trận ghép là S·R hay R·S, vì sao? (b) Tính S·R và R·S, có bằng nhau không?
- Bài làm: (a) S·R vì phép nhân thực hiện từ S·R khác R·S (C); (b) không làm
- Điểm: 0,4/1
- Đáp án: (a) S·R. Đọc **từ phải sang trái** như hàm hợp: (S·R)·v = S(R(v)), ma trận đứng sát vector chạy trước. (b) S·R = `[[1, -1], [1, 0]]`; R·S = `[[0, -1], [1, 1]]`. Khác nhau: quay rồi trượt khác trượt rồi quay, nên phép nhân ma trận **không giao hoán**.

**Q8.** Vì sao phép tịnh tiến không viết được bằng ma trận 2×2?
- Bài làm: ma trận 2×2 chỉ tương tác được với ma trận có kích thước tối đa là 2, biểu diễn vector có một đầu là gốc tọa độ; kết quả cũng là vector có một đầu là gốc tọa độ (Đ)
- Điểm: 0,4/1
- Đáp án: mọi ma trận đều giữ gốc tọa độ đứng yên: A·(0, 0) = (0, 0). Tịnh tiến lại đưa gốc đến (tx, ty) ≠ (0, 0), nên nó không tuyến tính. Cách giải quyết trong robotics là **tọa độ đồng nhất (homogeneous coordinates)**: thêm số 1, viết (x, y, 1) và dùng ma trận 3×3 `[[R, t], [0 0 1]]`.

## Thẻ Anki

```
#separator:pipe
#html:false
#notetype:Basic
#deck:Robotics
#tags column:3
Hai cột của ma trận 2×2 cho biết gì?|Cột 1 = nơi î = (1,0) đến; cột 2 = nơi ĵ = (0,1) đến sau phép biến đổi.|math linalg week02
Ma trận quay góc θ ngược chiều kim đồng hồ (2D)?|[[cos θ, -sin θ], [sin θ, cos θ]]. Dấu trừ ở hàng 1 cột 2. Quay 90°: [[0, -1], [1, 0]].|math rotation week02
Cách tính A·(x, y) theo cột?|x·(cột 1 của A) + y·(cột 2 của A). Ví dụ [[1,2],[3,4]]·(1,1) = (1,3) + (2,4) = (3,7).|math linalg week02
Quay R trước rồi shear S: ma trận ghép là gì?|S·R. Đọc từ phải sang trái: (S·R)v = S(R(v)), ma trận sát vector chạy trước. Nói chung S·R ≠ R·S.|math linalg week02
Linearly dependent nghĩa là gì?|Một vector viết được bằng tổ hợp của các vector còn lại, nên thêm nó vào không mở rộng span. Ví dụ (2,4) = 2·(1,2).|math linalg week02
Vì sao tịnh tiến không biểu diễn được bằng ma trận 2×2?|Mọi ma trận giữ gốc tọa độ đứng yên (A·0 = 0), còn tịnh tiến dời gốc đi. Giải pháp: tọa độ đồng nhất (x, y, 1) với ma trận 3×3 [[R, t], [0 0 1]].|math homogeneous week02
```
