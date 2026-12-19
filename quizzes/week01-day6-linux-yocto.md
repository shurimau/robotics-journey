# Week 1 · Day 6 — Linux, Yocto and BitBake baseline test

- **Ngày làm:** 2026-12-19
- **Mục đích:** đo kiến thức Linux hệ thống, kernel, Yocto và BitBake trước khi học, làm không tra cứu, khoảng 60 phút
- **Điểm:** 2,55/15 (17%)
- **Mức tự tin:** C = chắc, Đ = đoán, K = không biết

## Kết quả theo mảng

| Mảng | Câu | Điểm | Nhận xét |
|---|---|---|---|
| Linux, kernel | A1–A5 | 1,5/5 | Biết `compatible`, khác biệt built-in/module; chưa nhớ lệnh |
| Khái niệm Yocto | B1–B6 | 1,05/6 | Nắm BitBake, layer, `MACHINE`; chưa biết thứ tự task, phụ thuộc, `.bbappend`, toán tử biến |
| Thực hành | C1–C4 | 0/4 | Chưa viết recipe, chưa debug lỗi build |

## Phát hiện chính

Đã từng **chạy** build Yocto theo hướng dẫn nhưng chưa **viết hay sửa** recipe. Ghi K trung thực ở mọi câu không biết. Cần một lộ trình Yocto riêng: viết recipe, `.bbappend`, biến và toán tử, debug lỗi build.

## Đề, bài làm và đáp án

### Phần A: Linux hệ thống và kernel

**A1.** Process và thread khác nhau thế nào? Trong kernel biểu diễn bằng gì, tạo bằng system call nào?
- Bài làm: (K)
- Điểm: 0/1
- Đáp án: process có không gian bộ nhớ riêng; thread trong cùng process chia sẻ bộ nhớ, file và tài nguyên. Trong kernel cả hai là `task_struct`, tạo bằng `clone()`; cờ quyết định chia sẻ gì (`fork()` không chia sẻ bộ nhớ, `pthread_create` dùng `CLONE_VM | CLONE_FILES | ...`).

**A2.** Platform driver được ghép với node device tree bằng gì?
- Bài làm: thông qua trường compatible (Đ)
- Điểm: 0,5/1
- Đáp án: DT: thuộc tính `compatible`. Driver: bảng `of_device_id` gắn vào `platform_driver.driver.of_match_table`. Khớp chuỗi thì kernel gọi `probe()`.

**A3.** Built-in (`=y`) khác module (`=m`)? Lệnh xem module đang nạp, nạp module kèm phụ thuộc?
- Bài làm: built-in sẽ load chung với kernel, loadable module có thể load hoặc gỡ runtime. Lệnh thì không nhớ (Đ)
- Điểm: 0,5/1
- Đáp án: khái niệm đúng. `lsmod` xem module; `modprobe <tên>` nạp kèm phụ thuộc (theo `modules.dep`); `insmod` không tự nạp phụ thuộc; gỡ bằng `rmmod` hoặc `modprobe -r`.

**A4.** Với service `docker`: xem trạng thái, xem log, bật tự chạy khi boot?
- Bài làm: (K)
- Điểm: 0/1
- Đáp án: `systemctl status docker`; `journalctl -u docker` (`-f` để theo dõi); `systemctl enable docker` (`--now` để chạy luôn).

**A5.** PREEMPT_RT khác kernel thường thế nào? Một công cụ đo latency?
- Bài làm: PREEMPT_RT là cấu hình kernel ở chế độ realtime. cyclist (K)
- Điểm: 0,5/1
- Đáp án: gần như toàn bộ kernel có thể bị ngắt ngang: spinlock thành `rt_mutex` có kế thừa độ ưu tiên, IRQ chạy thành thread, nên độ trễ xấu nhất có giới hạn và đoán trước được. Công cụ: `cyclictest` (gói rt-tests).

### Phần B: Khái niệm Yocto và BitBake

**B1.** BitBake, recipe, layer, `MACHINE`, `DISTRO` là gì?
- Bài làm: Bitbake là yocto engine, quản lý chạy các tác vụ. Recipe là cấu hình của từng pkg, layer là nhóm các recipe liên quan. MACHINE là đại diện cho target board đang build, DISTRO không biết (Đ)
- Điểm: 0,8/1
- Đáp án: recipe (`.bb`) là công thức build một phần mềm (lấy nguồn ở đâu, patch gì, build và cài thế nào). `DISTRO` là chính sách cả hệ thống: init system, `DISTRO_FEATURES`, thư viện C...

**B2.** Thứ tự các task chính khi build một recipe?
- Bài làm: do_fetch -> do_config -> do_compile -> ... (K)
- Điểm: 0,25/1
- Đáp án: `do_fetch` → `do_unpack` → `do_patch` → `do_configure` → `do_compile` → `do_install` → `do_package` → `do_package_write_rpm` (hoặc ipk) → `do_populate_sysroot`; image dùng các gói trong `do_rootfs`.

**B3.** `DEPENDS` khác `RDEPENDS`?
- Bài làm: (K)
- Điểm: 0/1
- Đáp án: `DEPENDS` cần lúc build (ví dụ `DEPENDS = "openssl"`). `RDEPENDS:${PN}` cần lúc chạy trên board (ví dụ `RDEPENDS:${PN} = "python3-core"`).

**B4.** `.bbappend` dùng làm gì? Thêm patch vào recipe kernel từ layer riêng?
- Bài làm: (K)
- Điểm: 0/1
- Đáp án: sửa thêm recipe của layer khác mà không đụng file gốc. Đặt `meta-mine/recipes-kernel/linux/linux-<tên>_%.bbappend` (`%` khớp mọi phiên bản):
  ```
  FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
  SRC_URI += "file://0001-my-fix.patch"
  ```

**B5.** Toán tử `=`, `?=`, `??=`, `:=`; vì sao `:append = " foo"` cần dấu cách; `+=` khác `:append`?
- Bài làm: (K)
- Điểm: 0/1
- Đáp án: `=` gán, tính lúc dùng; `:=` tính ngay lúc gán; `?=` gán nếu chưa có; `??=` mặc định yếu nhất, chỉ dùng khi đến cuối không ai gán. `:append` không tự thêm dấu cách và áp dụng cuối cùng sau mọi phép gán; `+=` tự thêm dấu cách nhưng áp dụng tại chỗ, một phép `=` sau đó ghi đè mất.

**B6.** Tìm recipe cung cấp gói; xem giá trị cuối của biến; mở shell trong môi trường build?
- Bài làm: (K)
- Điểm: 0/1
- Đáp án: (a) `bitbake-layers show-recipes`, `oe-pkgdata-util find-path <file>`; (b) `bitbake -e <recipe> | grep ^VAR=` hoặc `bitbake-getvar VAR`; (c) `bitbake -c devshell <recipe>`.

### Phần C: Thực hành

**C1.** Viết recipe tối thiểu `hello_1.0.bb` biên dịch `files/hello.c`, cài vào `/usr/bin`.
- Bài làm: (K)
- Điểm: 0/1
- Đáp án:
  ```
  SUMMARY = "Hello"
  LICENSE = "MIT"
  LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"
  SRC_URI = "file://hello.c"
  S = "${WORKDIR}"
  do_compile() {
      ${CC} ${CFLAGS} ${LDFLAGS} hello.c -o hello
  }
  do_install() {
      install -d ${D}${bindir}
      install -m 0755 hello ${D}${bindir}
  }
  ```

**C2.** Lỗi `do_compile` của gói `foo`: các bước tìm nguyên nhân?
- Bài làm: (K)
- Điểm: 0/1
- Đáp án: (1) đọc `tmp/work/<arch>/foo/<ver>/temp/log.do_compile` (BitBake in đường dẫn); (2) xem `run.do_compile`; (3) tìm dòng `error:` đầu tiên; (4) `bitbake -c devshell foo` thử tay; (5) kiểm tra `DEPENDS` và patch; (6) `bitbake foo` lại. Có `rm_work` thì thêm `RM_WORK_EXCLUDE += "foo"`.

**C3.** (a) Thêm gói vào `IMAGE_INSTALL` rồi chạy gì? (b) Build lại sạch một recipe bỏ qua sstate? (c) `clean`, `cleansstate`, `cleanall`?
- Bài làm: (K)
- Điểm: 0/1
- Đáp án: (a) `bitbake <image>`; (b) `bitbake -c cleansstate foo && bitbake foo`; (c) `clean` xóa thư mục làm việc; `cleansstate` xóa thêm sstate; `cleanall` xóa thêm nguồn đã tải.

**C4.** Board chạy ROS không nhận talker từ PC: kiểm tra gì, theo thứ tự?
- Bài làm: (K)
- Điểm: 0/1
- Đáp án: (1) mạng: `ip addr`, cùng subnet, `ping` hai chiều; (2) tường lửa PC (`ufw status`); (3) multicast (`ros2 multicast receive` / `send`); (4) cùng `ROS_DOMAIN_ID`, cùng `RMW_IMPLEMENTATION`, không giới hạn discovery về localhost; (5) `ros2 daemon stop`; (6) `ros2 topic list` mỗi bên.

## Thẻ Anki

```
#separator:pipe
#html:false
#notetype:Basic
#deck:Robotics
#tags column:3
Thứ tự task chính khi BitBake build một recipe?|do_fetch → do_unpack → do_patch → do_configure → do_compile → do_install → do_package → do_package_write_* → do_populate_sysroot; image dùng gói trong do_rootfs.|yocto bitbake week01
DEPENDS khác RDEPENDS?|DEPENDS: cần lúc build (thư viện, header). RDEPENDS:${PN}: cần lúc chạy trên board.|yocto week01
.bbappend dùng để làm gì? Thêm patch kernel thế nào?|Sửa thêm recipe của layer khác mà không đụng file gốc. linux-renesas_%.bbappend: FILESEXTRAPATHS:prepend := "${THISDIR}/files:" và SRC_URI += "file://0001-fix.patch".|yocto bbappend week01
:append khác += thế nào?|:append không tự thêm dấu cách (phải viết " foo") và áp dụng cuối cùng, sau mọi phép gán. += tự thêm dấu cách nhưng áp dụng tại chỗ, một phép = sau đó sẽ ghi đè mất.|yocto syntax week01
Xem giá trị cuối của một biến BitBake?|bitbake -e <recipe> | grep ^VAR= (hoặc bitbake-getvar VAR).|yocto debug week01
Log lỗi do_compile nằm ở đâu?|tmp/work/<arch>/<recipe>/<ver>/temp/log.do_compile (script đã chạy: run.do_compile). Thử tay bằng bitbake -c devshell <recipe>.|yocto debug week01
clean, cleansstate, cleanall khác nhau thế nào?|clean: xóa thư mục làm việc. cleansstate: xóa thêm kết quả trong sstate. cleanall: xóa thêm cả mã nguồn đã tải (downloads).|yocto week01
Platform driver ghép với node device tree bằng gì?|DT: thuộc tính compatible. Driver: bảng of_device_id gắn vào driver.of_match_table. Khớp chuỗi thì kernel gọi probe().|kernel dt week01
Lệnh xem trạng thái, log và bật tự chạy một service systemd?|systemctl status X; journalctl -u X (-f để theo dõi); systemctl enable --now X.|linux systemd week01
lsmod, modprobe, insmod khác nhau gì?|lsmod: xem module đang nạp. modprobe: nạp module kèm phụ thuộc (modules.dep). insmod: nạp đúng một file .ko, không tự nạp phụ thuộc.|linux kernel week01
```
