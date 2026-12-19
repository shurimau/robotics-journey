# Week 1 · Day 6 — Quiz: ROS 2 communication + Yocto warm-up

- **Ngày làm:** 2026-12-19
- **Mục đích:** kiểm tra sau khi học node, topic, service, parameter, action, QoS, executor và các cách đưa ROS 2 lên Linux nhúng; 3 câu khởi động về Yocto từ buổi build hôm trước. Làm không tra cứu.
- **Điểm:** quiz 6,65/7 (95%); khởi động 2/3
- **Mức tự tin:** C = chắc, Đ = đoán, K = không biết

## Kết quả theo mảng

| Mảng | Câu | Điểm | Nhận xét |
|---|---|---|---|
| Yocto (khởi động) | K1–K3 | 2/3 | Ghi C cả 3 câu nhưng K1, K3 chỉ đúng một nửa: tự tin hơn mức hiểu |
| Cơ chế giao tiếp | Q1 | 1/1 | Chọn đúng topic, service, action, parameter |
| QoS | Q2–Q3 | 1,75/2 | Thiếu giải thích "request vs offer" |
| Executor | Q4 | 1/1 | Chưa nhắc callback group |
| Triển khai trên Linux nhúng | Q5 | 1/1 | |
| CLI turtlesim | T1–T2 | 1,9/2 | Sai dấu giá trị theta |

## Phát hiện chính

Phần ROS 2 giao tiếp đã vững (95%, tăng mạnh so với 18% ở bài baseline). Phần Yocto còn hiểu theo cảm tính: sstate được dùng lại theo **chữ ký (hash) của từng tác vụ**, không phải theo "gói đã có hay chưa"; `rm_work` xóa **thư mục làm việc**, không xóa gói.

## Đề, bài làm và đáp án

### Khởi động: Yocto

**K1.** `sstate-cache` chứa gì? Vì sao bản build thứ hai (cùng BSP, thêm Docker engine qua `meta-virtualization`, dùng chung sstate với bản trước) chỉ phải chạy thật khoảng 22% số tác vụ?
- Bài làm: sstate-cache chứa các pkg đã build xong và bản build sau dùng lại thư mục này nên chỉ phải chạy những pkg chưa có (C)
- Điểm: 0,5/1
- Đáp án: sstate lưu **kết quả của từng tác vụ** (populate_sysroot, package...). Mỗi tác vụ có một **chữ ký (hash)** tính từ recipe, cấu hình, các biến liên quan và chữ ký của các phụ thuộc. Chỉ khi chữ ký trùng thì mới dùng lại. Bản build thứ hai phải chạy lại vì: (1) recipe mới chưa từng build (docker, containerd, runc, go); (2) recipe cũ nhưng chữ ký đổi do `DISTRO_FEATURES` thêm `virtualization docker` (kernel, systemd...) và kích thước rootfs đổi (các tác vụ tạo image). Gói "đã có" mà cấu hình khác vẫn build lại.

**K2.** Vì sao đặt `BB_NUMBER_THREADS` trong `conf/site.conf` thay vì `local.conf`?
- Bài làm: Vì nếu đặt trong local.conf thì bước apply patch có liên quan sau đó sẽ bị lỗi, bitbake chỉ ghi đè conf trong site.conf khi trong local.conf không có nên không ảnh hưởng (C)
- Điểm: 1/1
- Đáp án: (1) Có patch sửa `local.conf` theo vị trí dòng, sửa file trước có thể làm patch lỗi. (2) BitBake đọc `site.conf` trước `local.conf`; phép gán đọc sau thắng, nên giá trị trong `site.conf` có hiệu lực khi `local.conf` không đặt biến đó.

**K3.** `rm_work` làm gì? Được gì, mất gì?
- Bài làm: để xóa các pkg đã build xong, tối ưu dung lượng khi build (C)
- Điểm: 0,5/1
- Đáp án: xóa **thư mục làm việc** `tmp/work/<recipe>/...` (mã nguồn đã giải nén, file `.o`) sau khi recipe build xong. Vẫn giữ gói, sysroot, `deploy/`, sstate và log `temp/`. Được: tiết kiệm rất nhiều ổ đĩa. Mất: khó debug khi lỗi (không còn mã nguồn và thư mục build, không dùng được `devshell`), build lại recipe phải giải nén lại.

### ROS 2: giao tiếp

**Q1.** Topic, service, action hay parameter? (a) camera gửi ảnh 30 fps; (b) đổi tốc độ tối đa lúc robot đang chạy; (c) đi tới điểm X mất 20 giây, cần tiến độ và hủy được; (d) hỏi % pin một lần.
- Bài làm: (a) topic; (b) parameter; (c) action; (d) service (C)
- Điểm: 1/1
- Đáp án: đúng. (b) là cấu hình đổi được lúc chạy, không phải dòng dữ liệu.

**Q2.** Publisher QoS `BEST_EFFORT`, subscriber `RELIABLE`: chuyện gì xảy ra, vì sao?
- Bài làm: không giao tiếp được, Publisher cũng phải là RELIABLE (C)
- Điểm: 0,75/1
- Đáp án: không kết nối. QoS theo kiểu **request vs offer**: subscriber yêu cầu `RELIABLE`, publisher chỉ cung cấp `BEST_EFFORT` (thấp hơn yêu cầu) nên không tương thích, ROS báo "incompatible QoS". Sửa: publisher lên `RELIABLE` **hoặc** subscriber xuống `BEST_EFFORT`. Chiều ngược lại (pub `RELIABLE`, sub `BEST_EFFORT`) vẫn kết nối.

**Q3.** Subscriber đến muộn muốn nhận bản tin cuối cùng (ví dụ `/map`): đặt QoS gì, ở đâu?
- Bài làm: Đặt Transient local ở cả Pub và Sub (C)
- Điểm: 1/1
- Đáp án: durability `TRANSIENT_LOCAL` ở cả hai phía; publisher dùng history `KEEP_LAST` depth ≥ 1 để giữ bản tin.

**Q4.** Executor làm gì? `SingleThreadedExecutor` khác `MultiThreadedExecutor` thế nào?
- Bài làm: Executor quyết định xem callback nào được chạy. SingleThreadedExecutor chạy từng callback lần lượt còn MultiThreadedExecutor có thể chạy nhiều callback song song (C)
- Điểm: 1/1
- Đáp án: đúng. Thêm: chạy song song thật chỉ khi callback thuộc group `Reentrant` hoặc ở các group khác nhau; mặc định mọi callback trong node cùng một group `MutuallyExclusive` nên vẫn lần lượt.

**Q5.** Theo ROS2 Installation Guide của Renesas cho RZ/V2H, có 2 cách đưa ROS 2 lên board. Đó là gì, mỗi cách một ưu điểm?
- Bài làm: Một cách là build ros2 chung với yocto, cách còn lại là chạy ros 2 với docker trên board. Cách 1 có ưu điểm là tối ưu bộ nhớ. Cách 2 build và bổ sung pkg đơn giản hơn (C)
- Điểm: 1/1
- Đáp án: (1) Yocto + `meta-ros`: ROS nằm trong rootfs, image gọn, chạy trực tiếp, kiểm soát phiên bản và license, hợp làm sản phẩm. (2) Board chạy Linux có Docker engine, ROS nằm trong container Ubuntu: dùng được cả kho apt của ROS, thêm gói nhanh, hợp đánh giá và prototype.

### CLI turtlesim

**T1.** (a) Liệt kê topic kèm kiểu message; (b) in liên tục `/turtle1/pose`.
- Bài làm: (a) `ros2 topic list -t`; (b) `ros2 topic echo /turtle1/pose` (C)
- Điểm: 1/1

**T2.** (a) Đặt parameter `background_r` của `/turtlesim` thành 150; (b) gửi goal cho `/turtle1/rotate_absolute` với `theta` = 1.57, in feedback.
- Bài làm: (a) `ros2 param set /turtlesim background_r 150`; (b) `ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -1.57}" --feedback` (C)
- Điểm: 0,9/1
- Đáp án: (a) đúng. (b) đúng cú pháp nhưng giá trị phải là `"{theta: 1.57}"`; sai dấu là rùa quay về hướng khác.

## Thẻ Anki

```
#separator:pipe
#html:false
#notetype:Basic
#deck:Robotics
#tags column:3
sstate-cache dùng lại kết quả theo tiêu chí nào?|Theo chữ ký (hash) của từng tác vụ, tính từ recipe, cấu hình, biến liên quan và chữ ký của các phụ thuộc. Gói đã build nhưng cấu hình đổi thì chữ ký đổi, phải build lại.|yocto sstate week01
rm_work xóa gì và giữ gì?|Xóa thư mục làm việc tmp/work/<recipe> (mã nguồn giải nén, file .o) sau khi recipe build xong. Giữ gói, sysroot, deploy, sstate và log temp/. Đổi lại khó debug khi lỗi.|yocto rm_work week01
Vì sao pub BEST_EFFORT + sub RELIABLE không kết nối được?|QoS theo kiểu request vs offer: sub yêu cầu RELIABLE, pub chỉ cung cấp BEST_EFFORT (thấp hơn) nên không tương thích. Sửa: pub lên RELIABLE hoặc sub xuống BEST_EFFORT. Chiều ngược lại thì vẫn kết nối được.|ros2 qos week01
Subscriber đến muộn muốn nhận bản tin cuối cùng thì đặt QoS gì?|Durability TRANSIENT_LOCAL ở cả pub và sub; pub dùng history KEEP_LAST depth >= 1 để giữ bản tin.|ros2 qos week01
MultiThreadedExecutor có tự chạy song song mọi callback không?|Không. Mặc định các callback trong một node cùng thuộc một group MutuallyExclusive nên vẫn chạy lần lượt. Muốn song song phải dùng group Reentrant hoặc tách ra nhiều group.|ros2 executor week01
```
