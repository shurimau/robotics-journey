# Week 1 · Day 1 — Math diagnostic test

- **Ngày làm:** 2026-12-14
- **Mục đích:** đánh giá đầu vào, làm không tra cứu, giới hạn 40 phút
- **Điểm:** 3,25/15 (22%)
- **Mức tự tin:** C = chắc, Đ = đoán, K = không biết

## Kết quả theo mảng

| Mảng | Câu | Điểm | Nhận xét |
|---|---|---|---|
| Giải tích (calculus) | C3, C4 | 1,67/2 (83%) | Vững: nhớ đúng đạo hàm riêng (partial derivative) và quy tắc đạo hàm hàm hợp (chain rule) |
| Đại số tuyến tính (linear algebra) và phép quay | A1–A4, B1–B4, C1–C2 | 1,33/10 (13%) | Cần học lại từ gốc |
| Xác suất (probability) | D1–D3 | 0,25/3 (8%) | Chưa có nền tảng, sẽ học ở giai đoạn 3 cùng Kalman filter |

## 3 phát hiện chính

1. **Nhầm phép nhân ma trận (matrix multiplication) với nhân từng phần tử (element-wise multiplication).** Lỗi này xuất hiện ở cả A1 và A2. Quy tắc đúng: lấy hàng nhân với cột rồi cộng lại.
2. **Đổi hệ tọa độ mà quên phép quay (B3, tự đánh giá "chắc" nhưng sai).** Phải quay điểm theo hướng của robot trước, rồi mới cộng vị trí robot.
3. **Xác suất:** có trực giác đúng là dùng trung bình có trọng số (weighted average), nhưng chưa có công cụ để tính: quy tắc 68–95–99,7, công thức Bayes, kết hợp phương sai (variance).

## Đề, bài làm và đáp án

### Phần A: Vector và ma trận

**A1.** Cho a = (1, 2, 2) và b = (2, 0, 1). Tính tích vô hướng a·b, độ dài |a| và tích có hướng a × b.
- Bài làm: a·b = (2, 0, 2) (Đ); |a| = 3 (C); a × b = (3, 2, 3) (Đ)
- Đáp án: a·b = 1·2 + 2·0 + 2·1 = **4**, kết quả là một số. |a| = 3 ✓. a × b = **(2, 3, −4)**. Kiểm tra: kết quả nhân vô hướng với a và với b đều bằng 0, tức là vuông góc với cả hai.

**A2.** Cho A = [[1, 2], [3, 4]] và B = [[0, 1], [1, 0]] (viết theo từng hàng). Tính AB và BA. Hai kết quả có bằng nhau không?
- Bài làm: AB = |0 2 3 0|; BA = |0 3 2 0|; khác nhau (Đ)
- Đáp án: AB = [[2, 1], [4, 3]], BA = [[3, 4], [1, 2]]. Khác nhau ✓. Nhân B bên phải thì đổi chỗ các cột của A, nhân B bên trái thì đổi chỗ các hàng.

**A3.** Với ma trận A ở câu A2, tính định thức det(A) và ma trận nghịch đảo A⁻¹.
- Bài làm: K
- Đáp án: det = 1·4 − 2·3 = **−2**. A⁻¹ = (1/det)·[[4, −2], [−3, 1]] = [[−2, 1], [1,5, −0,5]].

**A4.** Nói theo nghĩa hình học: det(M) = 0 có nghĩa là gì?
- Bài làm: K
- Đáp án: ma trận ép không gian xuống ít chiều hơn (ví dụ mặt phẳng bị ép thành đường thẳng), nên không có nghịch đảo. |det| là hệ số phóng to hoặc thu nhỏ diện tích hay thể tích. Trong robotics, det(Jacobian) = 0 là điểm kỳ dị (singularity).

### Phần B: Phép quay và biến đổi tọa độ

**B1.** Viết ma trận quay 2D R(θ). Quay điểm p = (1, 0) một góc 90° thì được điểm nào?
- Bài làm: (0, −1) (Đ)
- Đáp án: R(θ) = [[cos θ, −sin θ], [sin θ, cos θ]]. Góc dương là quay ngược chiều kim đồng hồ, nên kết quả là **(0, 1)**.

**B2.** Vì sao với ma trận quay ta có R⁻¹ = Rᵀ? Nêu hai tính chất đặc trưng của ma trận quay.
- Bài làm: quay cùng chiều và quay ngược chiều (Đ)
- Đáp án: các cột của R là các vector đơn vị vuông góc với nhau (orthonormal), nên RᵀR = I, suy ra Rᵀ = R⁻¹. Ngoài ra det(R) = +1, tức là không lật hình. Trực giác của bài làm đúng một phần: Rᵀ = R(−θ).

**B3.** Robot ở vị trí (2, 1), quay mặt về hướng 90° so với trục x của bản đồ. LiDAR thấy một vật ở (1, 0) trong hệ tọa độ của robot. Vật đó nằm ở đâu trên bản đồ?
- Bài làm: (3, 1) (C)
- Đáp án: **(2, 2)**. Quay trước: R(90°)·(1, 0) = (0, 1). Sau đó tịnh tiến: (0, 1) + (2, 1) = (2, 2).

**B4.** Viết ma trận biến đổi đồng nhất (homogeneous transform) 3×3 cho câu B3. Vì sao robotics hay dùng dạng này?
- Bài làm: K
- Đáp án: T = [[0, −1, 2], [1, 0, 1], [0, 0, 1]]. T·(1, 0, 1) = (2, 2, 1). Ma trận này gộp quay và tịnh tiến vào một phép nhân, nên đi qua nhiều hệ tọa độ (map → base → lidar) chỉ cần nhân các ma trận nối tiếp nhau.

### Phần C: Trị riêng và giải tích

**C1.** Tìm trị riêng (eigenvalue) của [[2, 0], [0, 3]] và [[2, 1], [1, 2]].
- Bài làm: K
- Đáp án: ma trận thứ nhất là ma trận chéo, nên trị riêng là **2 và 3**. Ma trận thứ hai: giải (2 − λ)² − 1 = 0 được **λ = 1 và λ = 3**, với vector riêng lần lượt là (1, −1) và (1, 1).

**C2.** Giải thích bằng lời: trị riêng và vector riêng có ý nghĩa gì?
- Bài làm: K
- Đáp án: vector riêng (eigenvector) là hướng mà ma trận chỉ kéo giãn hoặc co lại, không làm xoay. Trị riêng là hệ số giãn đó. Ứng dụng: xét độ ổn định của hệ điều khiển, vẽ elip độ bất định trong Kalman filter.

**C3.** Cho f(x, y) = x²·y + sin(y). Tính ∂f/∂x, ∂f/∂y và gradient tại (1, 0).
- Bài làm: ∂f/∂x = 2yx; ∂f/∂y = x² + cos(y) (Đ)
- Đáp án: hai đạo hàm riêng đúng ✓. Gradient tại (1, 0) = **(0, 2)**. Bài làm thiếu bước thay số.

**C4.** x = L·cos(θ(t)). Tính dx/dt.
- Bài làm: −θ'(t)·L·sin(θ(t)) (Đ)
- Đáp án: đúng ✓

### Phần D: Xác suất

**D1.** Cảm biến đo theo phân phối chuẩn, trung bình 2,0 m, độ lệch chuẩn 0,1 m. Bao nhiêu phần trăm số lần đo nằm trong [1,9; 2,1] m?
- Bài làm: 98% (Đ)
- Đáp án: **≈ 68%**. Quy tắc 68–95–99,7 cho các khoảng ±1σ, ±2σ, ±3σ. Đoạn [1,9; 2,1] là ±1σ.

**D2.** P(thấy cửa | có cửa) = 0,9; P(thấy cửa | không có cửa) = 0,2; P(có cửa) = 0,3. Cảm biến báo "thấy cửa". Xác suất thật sự có cửa là bao nhiêu?
- Bài làm: 0,21 (Đ)
- Đáp án: theo công thức Bayes, 0,9·0,3 / (0,9·0,3 + 0,2·0,7) = 0,27/0,41 ≈ **0,66**. Mẫu số là tổng xác suất cảm biến báo "thấy cửa", gồm cả trường hợp đúng lẫn báo nhầm.

**D3.** Hai cảm biến độc lập đo cùng một đại lượng, phương sai lần lượt là 1 và 4. Kết hợp thế nào? Phương sai sau khi kết hợp là bao nhiêu?
- Bài làm: trung bình có trọng số; phương sai mới 1,6 (Đ)
- Đáp án: trọng số tỉ lệ nghịch với phương sai: 0,8·x₁ + 0,2·x₂. Phương sai mới = 1/(1/1 + 1/4) = **0,8**, nhỏ hơn cả cảm biến tốt nhất. Thêm thông tin thì độ bất định luôn giảm. Đây là phần lõi của Kalman filter.

## Thẻ Anki rút ra

1. Phép nhân ma trận AB: phần tử (i, j) = hàng i của A nhân với cột j của B, rồi cộng lại.
2. a·b (dot product) = a₁b₁ + a₂b₂ + a₃b₃, kết quả là một số.
3. R(θ) 2D = [[cos θ, −sin θ], [sin θ, cos θ]], góc dương là ngược chiều kim đồng hồ.
4. Đổi điểm từ hệ robot sang hệ bản đồ: p_map = R(θ_robot)·p_robot + vị trí robot. Quay trước, tịnh tiến sau.
5. Quy tắc 68–95–99,7 cho các khoảng ±1σ, ±2σ, ±3σ của phân phối chuẩn.
