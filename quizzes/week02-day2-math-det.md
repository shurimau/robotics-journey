# Week 2 · Day 2 — Quiz: 3D transforms và định thức (3Blue1Brown tập 5–6)

- **Ngày làm:** 2026-12-22
- **Mục đích:** kiểm tra sau khi xem tập 5 (biến đổi tuyến tính 3D) và tập 6 (định thức). Làm không xem lại video.
- **Điểm:** 4,5/5 (90%)
- **Mức tự tin:** C = chắc, Đ = đoán, K = không biết
- **Quy ước:** `[[a, b], [c, d]]` = hàng 1 là `a b`, hàng 2 là `c d`

## Kết quả

| Mảng | Câu | Điểm | Nhận xét |
|---|---|---|---|
| Ma trận quay 3D | Q1 | 1/1 | Đúng; lỗi cũ "ghi cột thành hàng" đã hết |
| det và ý nghĩa hình học | Q2 | 1/1 | Đúng cả 4 ý |
| det của tích | Q3 | 1/1 | Giải thích bằng hình học tốt |
| det = 0 và nghịch đảo | Q4 | 1/1 | Đúng, nên nói rõ "nhiều input → cùng output" |
| Liên hệ robotics: kiểm tra ma trận quay | Q5 | 0,5/1 | `assert` viết ngược logic |

Tự tin: câu ghi C đều đúng; câu ghi Đ (Q5) là câu có lỗi, nên mức tự tin khớp với kết quả.

## Đề, bài làm và đáp án

**Q1.** Viết ma trận 3×3 quay 90° quanh trục z (ngược chiều kim đồng hồ nhìn từ trên xuống). î, ĵ, k̂ đi đâu? Áp cho (1, 2, 3).
- Bài làm: `[[0, -1, 0], [1, 0, 0], [0, 0, 1]]`. î → (0, 1, 0), ĵ → (−1, 0, 0). Kết quả (−2, 1, 3). (C)
- Điểm: 1/1
- Đáp án: đúng. Bổ sung: k̂ đứng yên vì nằm trên trục quay. Các cột lần lượt là nơi î, ĵ, k̂ đến.

**Q2.** det và ý nghĩa hình học: (a) `[[3, 0], [0, 2]]` (b) `[[1, 1], [0, 1]]` (c) `[[1, 2], [2, 4]]` (d) `[[0, 1], [1, 0]]`
- Bài làm: (a) 6, diện tích tăng 6 lần. (b) 1, diện tích giữ nguyên. (c) 0, không gian bị ép xuống một đường thẳng. (d) −1, diện tích giữ nguyên và orientation đảo ngược. (C)
- Điểm: 1/1
- Đáp án: đúng. (b) là shear; (c) hai cột cùng phương (phụ thuộc tuyến tính); (d) là phép lật qua đường y = x.

**Q3.** det(A) = 3, det(B) = −2. (a) det(A·B)? Giải thích bằng hình học. (b) Hình diện tích 5, áp B thì diện tích mới bao nhiêu, có bị lật không?
- Bài làm: (a) −6. B tăng diện tích 2 lần và đảo orientation; A tăng 3 lần, không đảo. Ghép lại: tăng 6 lần và bị đảo. (b) 10, bị lật. (C)
- Điểm: 1/1
- Đáp án: đúng. det(A·B) = det(A)·det(B): các hệ số nhân diện tích nhân với nhau.

**Q4.** det = 0 nghĩa là gì về hình học? Vì sao không có ma trận nghịch đảo?
- Bài làm: Không gian bị ép xuống chiều thấp hơn. Không có nghịch đảo vì có vô số kết quả biến đổi ngược lại. (C)
- Điểm: 1/1
- Đáp án: đúng ý. Nói rõ hơn: nhiều điểm đầu vào rơi vào **cùng một** điểm đầu ra, nên muốn đi ngược thì một điểm phải quay về nhiều chỗ, điều này không làm được. Ngoài ra các điểm nằm ngoài đường thẳng hay mặt phẳng bị ép thì không có điểm nào đi tới.

**Q5.** Hàm tạo ma trận quay 3×3 cho robot, test thấy det(R) = −1. (a) Điều đó cho biết gì? (b) Lỗi thường nằm ở đâu? (c) Viết một dòng `assert` bắt lỗi này.
- Bài làm: (a) Phép quay bị sai vì det của phép quay luôn bằng 1. (b) Đặt sai một cột. (c) `assert det(R) != 1` (Đ)
- Điểm: 0,5/1
- Đáp án:
  - (a) Đúng. Tên chính xác: đó là **phép lật** (reflection), không phải phép quay.
  - (b) Một phần. Các nguyên nhân hay gặp: sai dấu sin, đổi chỗ hai cột hoặc trục, ghi cột thành hàng ở một phần ma trận, dùng hệ tay trái trong khi ROS dùng hệ tay phải.
  - (c) Sai logic. `assert` ghi điều **phải đúng**, và số thực không so bằng `==` hay `!=`:
    ```cpp
    assert(std::abs(R.determinant() - 1.0) < 1e-6);
    assert((R.transpose() * R).isApprox(Eigen::Matrix3d::Identity()));
    ```

## Thẻ Anki

```
det âm nghĩa là gì? ; Không gian bị lật (orientation flips), diện tích nhân |det|
det = 0 vì sao không có nghịch đảo? ; Nhiều input rơi vào cùng output, không đi ngược lại được
det(AB) = ? ; det(A)·det(B), hai hệ số diện tích nhân nhau
Ma trận quay hợp lệ cần gì? ; det(R) = +1 và Rᵀ·R = I
assert kiểm tra số thực thế nào? ; abs(x - mong_đợi) < epsilon, không dùng == hay !=
```

## Tiếp theo

- 3Blue1Brown tập 7: ma trận nghịch đảo, column space, null space.
