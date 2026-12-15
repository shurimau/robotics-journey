# Week 1 · Day 2 — C and Modern C++ baseline test

- **Ngày làm:** 2026-12-15
- **Mục đích:** đo kiến thức C và Modern C++ trước khi học, làm không tra cứu, không compiler, giới hạn 60 phút
- **Điểm:** 2,7/15 (18%)
- **Mức tự tin:** C = chắc, Đ = đoán, K = không biết

## Kết quả theo mảng

| Mảng | Câu | Điểm | Nhận xét |
|---|---|---|---|
| C và bộ nhớ | A1–A4 | 1,25/4 | Số học con trỏ đúng. Hổng về lifetime (stack), nhầm `const int *` với `int *const`, chưa biết `volatile` |
| C++ cơ bản và RAII | B1–B4 | 1,45/4 | Hàm ảo (virtual) đúng. Chưa biết RAII, thứ tự huỷ object, virtual destructor |
| Move và smart pointer | C1–C3 | 0/3 | Chưa học |
| Template và lambda | D1–D2 | 0/2 | Chưa học |
| Đa luồng | E1–E2 | 0/2 | Chưa học |

## Phát hiện chính

1. **C: hiểu cú pháp con trỏ nhưng hổng về thời gian sống của biến (lifetime).** Biến cục bộ nằm trên stack và hết hạn khi hàm return. Đây là gốc của nhiều lỗi khó tìm.
2. **Modern C++ gần như chưa có.** `rclcpp` dùng `shared_ptr`, lambda callback và template ở khắp nơi, nên cần một lộ trình C++ riêng: learncpp.com, 1 giờ mỗi ngày trong tuần 1–3, test lại cuối tuần 3.
3. Lần sau, câu nào cũng ghi mức tự tin (A2, A4, B1, B3 bị thiếu).

## Đề, bài làm và đáp án

### Phần A: C và bộ nhớ

**A1.** Đoạn code sau in ra gì?
```c
int a[5] = {1, 2, 3, 4, 5};
int *p = a + 1;
printf("%d %d %zu\n", *(p + 2), p[-1], sizeof(a));
```
- Bài làm: 4 1 20 (C)
- Đáp án: **đúng**. `p` trỏ tới `a[1]`, nên `*(p + 2)` = `a[3]` = 4, `p[-1]` = `a[0]` = 1, `sizeof(a)` = 5 × 4 = 20.

**A2.** Hàm sau có lỗi gì? Nêu một cách sửa.
```c
char *make_name(void) {
    char buf[16];
    strcpy(buf, "robot");
    return buf;
}
```
- Bài làm: Tôi nghĩ buf là địa chỉ chứ không phải con trỏ, cách sửa là `*p = buf` sau đó return p
- Đáp án: `buf` nằm trên **stack**. Khi hàm return, vùng nhớ đó bị thu hồi, nên con trỏ trả về là **con trỏ treo (dangling pointer)**. Gán sang `p` rồi return `p` không sửa được vì `p` vẫn trỏ vào stack. (`return buf` hợp lệ về cú pháp: tên mảng tự chuyển thành con trỏ tới phần tử đầu, gọi là array decay.) Cách sửa:
  - Caller truyền buffer vào: `void make_name(char *out, size_t n)`. Cách phổ biến trong embedded.
  - `malloc`, và caller tự `free`.
  - `static char buf[16]` (không an toàn khi có nhiều thread).

**A3.** Khi nào cần `volatile`? Chỉ `volatile` có đủ để đồng bộ giữa hai thread không?
- Bài làm: K
- Đáp án: `volatile` bảo compiler không được bỏ bớt lần đọc/ghi. Dùng cho thanh ghi phần cứng (MMIO) và biến dùng chung với ISR (`readl`/`writel` trong kernel đã bọc việc này). **Không đủ cho đa luồng**: không đảm bảo atomic (`++x` = đọc, cộng, ghi), không đảm bảo thứ tự giữa các CPU. Dùng mutex hoặc `std::atomic`.

**A4.** `const int *p1;` và `int *const p2 = &x;` khác nhau thế nào?
- Bài làm: Dòng một là con trỏ hằng, không cho trỏ sang chỗ khác. Dòng hai là con trỏ trỏ tới hằng, không cho thay đổi giá trị
- Đáp án: hiểu đúng hai khái niệm nhưng **gán ngược**. Đọc từ phải sang trái:
  - `const int *p1`: con trỏ tới int hằng. **Không** sửa `*p1`, nhưng được đổi `p1`.
  - `int *const p2`: con trỏ hằng. **Không** đổi `p2`, nhưng được sửa `*p2`.

### Phần B: C++ cơ bản và RAII

**B1.** Nêu 2 điểm khác nhau giữa reference (`int&`) và pointer (`int*`).
- Bài làm: `int&` là tham chiếu, còn `int*` là tham trị nhưng giá trị ở đây là địa chỉ nên gần giống tham chiếu
- Đáp án: reference là **tên khác (alias)** của một biến có sẵn: phải khởi tạo ngay, không null, không đổi sang biến khác, dùng không cần `*`. Pointer là biến chứa địa chỉ: có thể null, đổi được, cần `*`. "Tham trị/tham chiếu" (pass by value/reference) là cách truyền tham số, một khái niệm khác.

**B2.** RAII là gì? `std::lock_guard` tốt hơn tự gọi `lock()`/`unlock()` ở chỗ nào?
- Bài làm: K
- Đáp án: RAII (Resource Acquisition Is Initialization): gói tài nguyên vào một object, **constructor lấy, destructor trả**. Destructor luôn chạy khi object ra khỏi scope, kể cả khi return sớm hay có exception, nên không quên giải phóng. `lock_guard` khoá trong constructor, mở khoá trong destructor. Giống `goto cleanup` trong C nhưng compiler tự làm.

**B3.** Chương trình sau in ra gì?
```cpp
struct A { A() { std::cout << "A"; } ~A() { std::cout << "a"; } };
struct B { B() { std::cout << "B"; } ~B() { std::cout << "b"; } };
int main() { A x; { B y; } A z; }
```
- Bài làm: A B b A
- Đáp án: `ABbAaa`. Thiếu phần cuối: khi `main` kết thúc, object bị huỷ **ngược thứ tự tạo**, `z` trước rồi `x`.

**B4.** `Sensor *s = new Lidar(); s->read(); delete s;` với `read()` và destructor đều `virtual`.
- Bài làm: (a) Lidar; (b) Sensor; (c) K
- Đáp án: (a) và (b) **đúng**. (c) `delete` qua con trỏ base: nếu destructor không virtual thì `~Lidar` không chạy (undefined behavior, thường rò rỉ tài nguyên). Quy tắc: class có hàm virtual thì destructor cũng virtual.

### Phần C: Move semantics và smart pointer

**C1.** `unique_ptr`, `shared_ptr`, `weak_ptr` dùng khi nào?
- Bài làm: K
- Đáp án:
  - `unique_ptr`: một chủ sở hữu duy nhất, dùng mặc định.
  - `shared_ptr`: nhiều chủ, đếm tham chiếu, object bị xoá khi chủ cuối cùng buông. ROS 2 dùng nhiều: `rclcpp::Node::SharedPtr`.
  - `weak_ptr`: xem mà không giữ, phá vòng tham chiếu giữa hai `shared_ptr`.

**C2.** Dòng nào không biên dịch được? Sau dòng (2), `m1` chứa gì?
```cpp
auto m1 = std::make_unique<Motor>();
std::unique_ptr<Motor> m2 = m1;             // (1)
std::unique_ptr<Motor> m3 = std::move(m1);  // (2)
```
- Bài làm: K
- Đáp án: dòng (1) lỗi vì `unique_ptr` không copy được (copy constructor bị xoá): hai chủ thì không biết ai xoá. Dòng (2) chuyển quyền sở hữu, `m1` thành `nullptr`.

**C3.** `std::move` thực sự làm gì?
- Bài làm: K
- Đáp án: `std::move` **chỉ ép kiểu** sang rvalue reference (`T&&`), nghĩa là "được phép lấy ruột object này". Move constructor mới là nơi lấy con trỏ bên trong rồi để nguồn ở trạng thái rỗng, không copy dữ liệu. Move một vector 1 triệu phần tử chỉ đổi vài con trỏ.

### Phần D: Template, lambda và STL

**D1.** Đoạn sau in ra gì?
```cpp
int count = 0;
auto f = [count]() mutable { return ++count; };
auto g = [&count]() { return ++count; };
f(); f(); g();
std::cout << count;
```
- Bài làm: K
- Đáp án: `1`. `f` bắt theo giá trị, giữ bản copy riêng (`mutable` cho sửa bản copy), nên biến ngoài vẫn 0. `g` bắt theo tham chiếu, tăng biến thật lên 1. ROS 2 dùng lambda làm callback rất nhiều.

**D2.** `template <typename T> T max_of(T a, T b)`, gọi `max_of(3, 2.5)` thì sao?
- Bài làm: K
- Đáp án: lỗi biên dịch: `T` suy ra `int` từ `3` và `double` từ `2.5`, mâu thuẫn. Sửa: `max_of<double>(3, 2.5)` hoặc `max_of(3.0, 2.5)`.

### Phần E: Đa luồng

**E1.** Hai thread cùng chạy `++counter` 100000 lần. Kết quả có luôn là 200000 không?
- Bài làm: K
- Đáp án: không. `++counter` gồm đọc, cộng, ghi; hai thread chen nhau làm mất lần cộng (**data race**, undefined behavior). Sửa: `std::atomic<int> counter`, hoặc `std::mutex` + `std::lock_guard` quanh `++counter`. Tương tự `atomic_t` và spinlock trong kernel.

**E2.** Deadlock là gì? Cách tránh khi khoá 2 mutex?
- Bài làm: K
- Đáp án: thread 1 giữ A chờ B, thread 2 giữ B chờ A, cả hai chờ mãi. Tránh: luôn khoá theo cùng thứ tự, hoặc `std::scoped_lock lk(a, b);` khoá cả hai cùng lúc an toàn.

## Thẻ Anki rút ra

1. Trả về địa chỉ mảng cục bộ từ hàm thì sao? → Con trỏ treo: stack bị thu hồi khi hàm return. Sửa: caller truyền buffer vào, hoặc malloc.
2. `const int *p` và `int *const p` khác nhau? → Cái đầu không sửa `*p`; cái sau không đổi `p`. Đọc từ phải sang trái.
3. `volatile` dùng khi nào, có đủ cho đa luồng không? → MMIO, biến dùng chung với ISR. Không đủ cho thread: dùng mutex hoặc `std::atomic`.
4. RAII là gì? → Constructor lấy tài nguyên, destructor trả; destructor luôn chạy khi ra khỏi scope.
5. Thứ tự huỷ object trong một scope? → Ngược với thứ tự tạo.
6. Tại sao base class cần virtual destructor? → `delete` qua con trỏ base thì destructor lớp con mới chạy.
7. `unique_ptr`, `shared_ptr`, `weak_ptr`? → Một chủ; nhiều chủ đếm tham chiếu; xem mà không giữ.
8. `std::move` làm gì? → Chỉ ép kiểu sang rvalue; move constructor mới lấy dữ liệu.
9. Lambda `[x]` và `[&x]`? → Bản sao lúc tạo lambda; biến thật.
10. `++counter` từ 2 thread có an toàn không? → Không (data race). Dùng `std::atomic` hoặc mutex.
11. Tránh deadlock khi khoá 2 mutex? → Cùng thứ tự khoá, hoặc `std::scoped_lock`.
