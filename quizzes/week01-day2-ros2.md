# Week 1 · Day 2 — ROS 2 baseline test

- **Ngày làm:** 2026-12-15
- **Mục đích:** đo kiến thức ROS 2 trước khi học, làm không tra cứu, giới hạn 30 phút
- **Điểm:** 2,1/12 (18%)
- **Mức tự tin:** C = chắc, Đ = đoán, K = không biết

## Kết quả theo mảng

| Mảng | Câu | Điểm | Nhận xét |
|---|---|---|---|
| Khái niệm | R1–R5 | 1,4/5 | Có ý đúng một phần nhưng theo mô hình ROS 1. Parameter bị hiểu nhầm thành kênh truyền dữ liệu |
| Middleware và mạng | R6–R8 | 0,25/3 | Chưa biết DDS, QoS, discovery |
| Công cụ và build | R9–R12 | 0,5/4 | Chưa dùng dòng lệnh `ros2` và `colcon` |

## Phát hiện chính

Đang hiểu ROS 2 theo mô hình của ROS 1: có master, mỗi process là một node. **ROS 2 không có master.** Các node tự tìm thấy nhau qua DDS (discovery), và một process có thể chứa nhiều node (composition). Khi học, nên ghi riêng một bảng "ROS 1 → ROS 2".

## Đề, bài làm và đáp án

### Phần 1: Khái niệm

**R1.** ROS 2 là gì? Có phải hệ điều hành không? Gồm những thành phần chính nào?
- Bài làm: ROS2 là bản nâng cấp của ROS1. Nó là hệ điều hành robot nhưng không thực sự là một hệ điều hành hoàn chỉnh. Hai thành phần chính là ros master và các client (Đ)
- Đáp án: ROS 2 **không phải hệ điều hành**. Nó là **middleware và bộ công cụ (framework)** chạy trên Linux, Windows hoặc macOS, gồm:
  - thư viện để viết node: `rclcpp` (C++), `rclpy` (Python)
  - lớp giao tiếp dựa trên DDS
  - công cụ: `ros2` CLI, RViz, rqt
  - hệ sinh thái package: Nav2, MoveIt...

  **Không có master.**

**R2.** Nêu 3 khác biệt quan trọng giữa ROS 1 và ROS 2.
- Bài làm: ROS1 dùng giao thức UDP/TCP. ROS2 dùng DDS, nhanh và ổn định hơn (K)
- Đáp án:
  1. Không có master, nên không có điểm mà hỏng là cả hệ thống dừng (single point of failure).
  2. Dùng DDS và QoS, chỉnh được độ tin cậy, độ trễ, lịch sử message cho từng topic.
  3. Hợp với hệ nhúng và real-time hơn: micro-ROS cho MCU, lifecycle node, nhiều node trong một process, bảo mật SROS2.

  Ý "ROS 1 dùng TCPROS/UDPROS, ROS 2 dùng DDS" là một khác biệt đúng.

**R3.** Node là gì? Một process có thể chứa nhiều node không?
- Bài làm: Node là một chương trình độc lập giao tiếp với master. Một process tương ứng với một node (Đ)
- Đáp án: node là một đơn vị xử lý làm **một việc**, ví dụ đọc LiDAR hay điều khiển motor. **Một process có thể chứa nhiều node** (composition, chạy bằng executor). Cách này giảm bộ nhớ và độ trễ, có ích trên board nhúng.

**R4.** Phân biệt topic, service, action, cho mỗi loại một ví dụ trên robot.
- Bài làm: Topic do một node khai báo và các node khác có thể sử dụng. Service là cơ chế một node cung cấp dịch vụ và nhận request từ các node khác. Action là một node yêu cầu node khác làm gì đó (Đ)
- Đáp án:
  - **Topic**: publish/subscribe, dữ liệu chạy liên tục, nhiều-nhiều. Ví dụ `/scan` (LiDAR), `/cmd_vel` (lệnh vận tốc).
  - **Service**: hỏi một lần, đáp một lần (request/response), cho việc ngắn. Ví dụ reset odometry.
  - **Action**: mục tiêu dài hạn, có phản hồi tiến độ (**feedback**) và **huỷ được (cancel)**. Ví dụ "đi tới điểm A", trả về khoảng cách còn lại trong lúc đi.

**R5.** Parameter trong ROS 2 dùng để làm gì?
- Bài làm: Để truyền thông tin giữa các node (Đ)
- Đáp án: parameter là **cấu hình** của node, ví dụ tốc độ tối đa, tần số đọc cảm biến, tên frame. Đặt được khi khởi động hoặc đổi trong lúc chạy. Không dùng để truyền dữ liệu.

### Phần 2: Middleware và mạng

**R6.** DDS là gì, vai trò trong ROS 2? RMW là gì?
- Bài làm: DDS là giao thức giao tiếp giữa các node (K)
- Đáp án: DDS (Data Distribution Service) là chuẩn publish/subscribe công nghiệp của OMG. Nó lo việc tìm nhau (discovery), truyền dữ liệu (transport) và QoS. **RMW** (ROS MiddleWare interface) là lớp trung gian giúp ROS 2 đổi được bên cung cấp DDS (Fast DDS mặc định, Cyclone DDS...), hoặc dùng Zenoh, mà không phải sửa code.

**R7.** QoS reliable và best effort: dữ liệu nào dùng chế độ nào?
- Bài làm: K
- Đáp án:
  - **Reliable**: dữ liệu không được mất, như lệnh điều khiển, bản đồ, trạng thái.
  - **Best effort**: dữ liệu cảm biến tần số cao như camera, LiDAR, nơi dữ liệu mới nhất quan trọng hơn dữ liệu bị mất.

  Publisher và subscriber phải có QoS **tương thích** thì mới nhận được dữ liệu.

**R8.** Node trên PC và node trên board RZ/V2H cùng mạng LAN tìm thấy nhau thế nào? `ROS_DOMAIN_ID` dùng để làm gì?
- Bài làm: K
- Đáp án: DDS tự động tìm nhau qua **multicast** trong mạng LAN. `ROS_DOMAIN_ID` chia mạng thành các nhóm riêng: chỉ những node cùng ID mới thấy nhau. Lưu ý: WSL2 mặc định chạy mạng NAT nên multicast không qua được, cần bật `networkingMode=mirrored`.

### Phần 3: Công cụ và build

**R9.** Lệnh liệt kê topic, xem dữ liệu một topic, publish một message từ dòng lệnh.
- Bài làm: K
- Đáp án:
  - `ros2 topic list`
  - `ros2 topic echo /chatter`
  - `ros2 topic pub /chatter std_msgs/msg/String "{data: 'hello'}"`

**R10.** `colcon` là gì? Workspace sau khi build có những thư mục nào? `source install/setup.bash` để làm gì?
- Bài làm: K
- Đáp án: `colcon` là công cụ build nhiều package một lúc (`ament_cmake`, `ament_python`). Workspace có `src/`, `build/`, `install/`, `log/`. `source install/setup.bash` nạp biến môi trường (đường dẫn thư viện, Python, package) để lệnh `ros2` tìm thấy package vừa build.

**R11.** Humble và Jazzy chạy trên Ubuntu nào, hỗ trợ đến khi nào?
- Bài làm: Jazzy chạy trên Ubuntu 24, hỗ trợ đến 2025 hay 2026 (Đ)
- Đáp án:
  - **Humble**: Ubuntu 22.04, hỗ trợ đến 5/2027.
  - **Jazzy**: Ubuntu 24.04, hỗ trợ đến 5/2029.

**R12.** Đưa ROS 2 vào image Yocto bằng meta-ros khác gì cài bằng `apt` trên Ubuntu?
- Bài làm: các package được built-in vào trong image (Đ)
- Đáp án: `apt` tải **gói đã build sẵn** cho máy chủ. Còn meta-ros biến **mỗi package ROS thành một recipe BitBake** (sinh tự động từ rosdistro bằng superflore). Recipe được **cross-compile từ mã nguồn** cho ARM64, BitBake giải quyết dependency (`DEPENDS`, `RDEPENDS`), rồi chọn những gì vào image qua `IMAGE_INSTALL` hoặc packagegroup.

## Thẻ Anki rút ra

1. ROS 2 có master không? → Không. Các node tự tìm nhau qua DDS discovery (multicast).
2. Lệnh "đi tới điểm A" dùng topic, service hay action? → Action, vì việc kéo dài, có feedback và huỷ được.
3. Parameter dùng để làm gì? → Cấu hình node, không dùng để truyền dữ liệu.
4. QoS cho camera, LiDAR? → Best effort. Publisher và subscriber phải có QoS tương thích.
5. `ROS_DOMAIN_ID` dùng để làm gì? → Chia mạng thành nhóm, chỉ các node cùng ID mới thấy nhau.
