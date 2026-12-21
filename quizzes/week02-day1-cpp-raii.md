# Week 2 · Day 1 — Quiz: C++ RAII, destructor, std::unique_ptr

- **Ngày làm:** 2026-12-21
- **Mục đích:** kiểm tra sau khi đọc learncpp 19.3 (Destructors), 22.1 (Smart pointers & move semantics), 22.5 (std::unique_ptr). Làm không tra cứu.
- **Điểm:** 4,4/5 (88%)
- **Mức tự tin:** C = chắc, Đ = đoán, K = không biết

## Kết quả theo mảng

| Mảng | Câu | Điểm | Nhận xét |
|---|---|---|---|
| RAII, exception | Q1 | 1/1 | Hiểu đúng stack unwinding |
| Thứ tự destructor | Q2 | 1/1 | Đúng thứ tự ngược với lúc tạo |
| Copy và move | Q3 | 0,9/1 | Kết luận đúng; gán việc cấm copy cho `make_unique` thay vì kiểu `unique_ptr` |
| Truyền vào hàm | Q4 | 1/1 | Chọn đúng `const T&` + `*sp` |
| Áp dụng ROS 2 | Q5 | 0,5/1 | Thấy lỗi dùng sau move, cách sửa sai |

## Phát hiện chính

Mức tự tin khớp với kết quả: 4 câu ghi C đều đúng, câu ghi Đ là câu duy nhất sai một phần. Điểm cần nhớ: sau `std::move` object cũ rỗng, mọi dữ liệu cần dùng phải lấy **trước** khi move.

## Đề, bài làm và đáp án

**Q1.** `auto p = std::make_unique<int[]>(1000); throw std::runtime_error("boom");` có leak không? A. có, `delete[]` không được gọi; B. không, stack unwinding vẫn gọi destructor của `p`; C. không, OS thu hồi ngay; D. chỉ không leak nếu có `catch`.
- Bài làm: B (C)
- Điểm: 1/1

**Q2.** Chương trình in gì?
```cpp
struct A { const char* n;
  A(const char* s) : n(s) { std::cout << "+" << n; }
  ~A() { std::cout << "-" << n; } };
int main() { A x("x"); { A y("y"); } A z("z"); }
```
- Bài làm: `+x+y-y+z-z-x` (C)
- Điểm: 1/1
- Đáp án: `y` hủy khi ra khỏi scope trong; cuối `main` hủy ngược thứ tự tạo: `z` rồi `x`.

**Q3.**
```cpp
auto a = std::make_unique<int>(7);   // (1)
auto b = a;                          // (2)
auto c = std::move(a);               // (3)
b = std::move(c);                    // (4)
```
Dòng nào không biên dịch được? Sau đó `a`, `b` chứa gì?
- Bài làm: dòng (2), vì make_unique không cho copy. `a` = nullptr, `b` = make_unique<int>(7) (C)
- Điểm: 0,9/1
- Đáp án: dòng (2). Lý do: copy constructor của **kiểu** `unique_ptr` bị `delete` (`make_unique` chỉ là hàm tạo). Sau đó `a == nullptr`, `c == nullptr`, `b` trỏ tới **chính** số 7 tạo ở (1); `std::move` không cấp phát mới. (Ghi chú đề: nếu bỏ (2) thì `b` chưa khai báo, (4) cũng lỗi; ý đề là giả sử `b` đã có.)

**Q4.** Hàm `void log(const Sensor& s);`, biến `std::unique_ptr<Sensor> sp`. Cách gọi đúng? A. `log(sp)`; B. `log(std::move(sp))`; C. `log(*sp)`; D. đổi hàm nhận `unique_ptr` by value rồi `log(std::move(sp))`.
- Bài làm: C (C)
- Điểm: 1/1
- Đáp án: C. Hàm chỉ đọc thì nhận tham chiếu, không lấy quyền sở hữu. D làm `sp` rỗng sau khi gọi.

**Q5.**
```cpp
auto msg = std::make_unique<std_msgs::msg::String>();
msg->data = "hello";
publisher_->publish(std::move(msg));
RCLCPP_INFO(get_logger(), "Sent: %s", msg->data.c_str());
```
Dòng cuối có vấn đề gì? Sửa thế nào?
- Bài làm: sau khi move thì msg đã null. Sửa: `publisher_->data.c_str()` (Đ)
- Điểm: 0,5/1
- Đáp án: `msg` là nullptr, biên dịch được nhưng chạy sẽ segfault. Publisher không giữ message nên `publisher_->data` không tồn tại. Sửa: log **trước** `publish`, hoặc chép `std::string sent = msg->data;` trước khi move rồi log `sent`.

## Thẻ Anki

```
Exception xảy ra giữa hàm, unique_ptr có leak không?;Không. Stack unwinding vẫn gọi destructor của unique_ptr.
Thứ tự gọi destructor trong cùng một scope?;Ngược thứ tự tạo (tạo sau hủy trước).
Vì sao unique_ptr không copy được?;Copy constructor của unique_ptr bị delete, tránh delete hai lần.
Sau auto c = std::move(a); thì a chứa gì?;nullptr. std::move chỉ chuyển quyền sở hữu, không tạo object mới.
Hàm chỉ đọc nhận unique_ptr<Sensor> sp thế nào?;void f(const Sensor&), gọi f(*sp).
Muốn log msg sau publisher_->publish(std::move(msg));?;Log trước publish hoặc chép data ra biến riêng trước khi move.
```
