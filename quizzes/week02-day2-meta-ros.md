# Week 2 · Day 2 — Quiz: meta-ros (ROS 2 recipes trong Yocto)

- **Ngày làm:** 2026-12-22
- **Mục đích:** kiểm tra sau khi đọc layer meta-ros (nhánh scarthgap): cách recipe ROS 2 được sinh ra, cách phụ thuộc trong `package.xml` thành biến BitBake, và blacklist. Làm không tra cứu.
- **Phạm vi file này:** chỉ phần kiến thức open source (meta-ros). Các câu về gói riêng của vendor không đưa lên đây.
- **Điểm:** 1,7/2 (85%)
- **Mức tự tin:** C = chắc, Đ = đoán, K = không biết

## Kết quả

| Mảng | Câu | Điểm | Nhận xét |
|---|---|---|---|
| package.xml → BitBake, sửa recipe sinh tự động | Q1 | 1/1 | Đúng cả 3 ý |
| Blacklist và bỏ chặn gói | Q2 | 0,7/1 | Ý (b) đúng; (a), (c) còn chung chung |

## Đề, bài làm và đáp án

**Q1.** Recipe `demo-nodes-cpp` (meta-ros2-humble) có:
```
ROS_BUILD_DEPENDS     = "rclcpp std-msgs ..."
ROS_BUILDTOOL_DEPENDS = "ament-cmake-native"
ROS_EXEC_DEPENDS      = "launch-ros rclcpp ..."
```
(a) Mỗi biến đổ vào `DEPENDS` hay `RDEPENDS`? (b) Vì sao `ament-cmake` có hậu tố `-native`? (c) Recipe ghi "DO NOT EDIT", muốn sửa thì làm thế nào?
- Bài làm: (a) DEPENDS / DEPENDS / RDEPENDS. (b) Vì nó được dùng trên chính máy hiện tại. (c) Dùng file bbappend (C)
- Điểm: 1/1
- Đáp án: (a) đúng. Bảng đầy đủ: `<build_depend>` → `ROS_BUILD_DEPENDS` → `DEPENDS`; `<buildtool_depend>` → `ROS_BUILDTOOL_DEPENDS` → `DEPENDS` (bản `-native`); `<build_export_depend>` → `ROS_EXPORT_DEPENDS` → `DEPENDS` (BitBake không có khái niệm "export"); `<exec_depend>` → `ROS_EXEC_DEPENDS` → `RDEPENDS`; `<test_depend>` chỉ để tham khảo. (b) `-native` = bản build cho **máy build** (x86), chạy trong lúc build, không cài lên board. (c) Recipe do **superflore** sinh từ `package.xml`; sửa bằng `.bbappend` đặt trong layer riêng có `BBFILE_PRIORITY` cao hơn.

**Q2.** Blacklist của meta-ros chặn `navigation2`. Một file cấu hình image lại ghi:
```
SKIP_RECIPE[navigation2] = ""
RDEPENDS:${PN}:remove = " nav2-rviz-plugins"
```
(a) Vì sao meta-ros chặn gói này? (b) Hai dòng trên làm gì? (c) Vì sao phải làm cả hai?
- Bài làm: (a) Vì navigation2 chứa một số gói gọi đến các gói không được hỗ trợ. (b) Bỏ chặn navigation2, sau đó xóa riêng nav2-rviz-plugins. (c) Vì cần một số gói trong navigation2 (Đ)
- Điểm: 0,7/1
- Đáp án: (a) `navigation2` RDEPENDS `nav2-rviz-plugins`, gói này cần Qt5/X11 (qua `rviz-ogre-vendor`). Image không có X11 → `ros-distro-recipe-blacklist.inc` chặn bằng `SKIP_RECIPE` khi `ROS_WORLD_SKIP_GROUPS` có `qt5`/`x11`. (b) Đúng. (c) Chỉ bỏ chặn mà vẫn kéo plugin thì build hỏng (plugin không build được); chỉ gỡ plugin mà không bỏ chặn thì gói vẫn bị bỏ qua. Cần cả hai để có Nav2 chạy trên board không màn hình X11.

## Thẻ Anki

```
<buildtool_depend> thành gì trong BitBake?;ROS_BUILDTOOL_DEPENDS → DEPENDS, dạng -native (chạy trên máy build).
Recipe meta-ros ghi "DO NOT EDIT" thì sửa thế nào?;Recipe do superflore sinh; sửa bằng .bbappend trong layer riêng có priority cao hơn.
Vì sao cần cả SKIP_RECIPE[navigation2]="" và RDEPENDS remove nav2-rviz-plugins?;Bỏ chặn mà vẫn kéo plugin (cần Qt/X11) thì build hỏng; gỡ plugin mà không bỏ chặn thì gói vẫn bị chặn.
```
