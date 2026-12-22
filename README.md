# Quản Trị Hệ Thống Trên Nền Tảng Linux (FE6092)

Tài liệu ôn tập và script thực hành môn Quản trị Linux trên nền tảng Samba AD DC (DC01 + Client2).

---

## Cấu Hình Môi Trường Ban Đầu

* [setup.md](setup.md): Hướng dẫn cấu hình card mạng ảo VMnet8 trên VMware Workstation.

---

## Script Thực Hành (chạy trên DC01)

Chạy bằng `bash sh/<ten>.sh` (hoặc `./sh/<ten>.sh`). Không dùng `sh`. Mỗi script đều có bản diễn tập `<ten>-demo.sh` đi kèm.

| Script | Công dụng |
| :--- | :--- |
| [sh/join.sh](sh/join.sh) | Tạo user/group miền (`gv`, `sv`, `gv1`, `gv2`, `sv1`, `sv2`) và in lệnh join miền cho Client2. |
| [sh/dhcp.sh](sh/dhcp.sh) | Cấu hình `isc-dhcp-server` (lease time, range, fixed/deny MAC). |
| [sh/dns.sh](sh/dns.sh) | Tạo forward zone, bản ghi `A` (`www` & `@`), reverse zone `10.in-addr.arpa` và `PTR`. |
| [sh/web.sh](sh/web.sh) | Tạo Apache2 Virtual Hosts kèm thư mục con tuỳ chọn (`en`, `vn`, ...). |
| [sh/perm.sh](sh/perm.sh) | Phân quyền `/srv/share` (Mode `1`: `chown` + user cục bộ; Mode `2`: `chmod` octal từng mục). |

---

## Danh Mục Lý Thuyết

1. [01-giao-dien-mang.md](docs/01-giao-dien-mang.md): Thay đổi giao diện mạng (Netplan tĩnh).
2. [02-vao-mien.md](docs/02-vao-mien.md): Cấu hình Client tham gia vào miền Active Directory.
3. [03-tai-khoan-mien-va-cuc-bo.md](docs/03-tai-khoan-mien-va-cuc-bo.md): Quản trị tài khoản trong miền và tài khoản cục bộ.
4. [04-dich-vu-dns.md](docs/04-dich-vu-dns.md): Cấu hình dịch vụ DNS phân giải tên miền.
5. [05-dich-vu-dhcp.md](docs/05-dich-vu-dhcp.md): Triển khai dịch vụ cấp phát địa chỉ IP (DHCP).
6. [06-dich-vu-web.md](docs/06-dich-vu-web.md): Triển khai máy chủ Web ảo (Apache2 Virtual Hosts).
7. [07-quyen-so-huu-va-tep-tin.md](docs/07-quyen-so-huu-va-tep-tin.md): Phân quyền và quyền sở hữu tập tin, thư mục.
8. [08-anh-xa-tep-tin.md](docs/08-anh-xa-tep-tin.md): Chia sẻ thư mục qua mạng bằng Samba và ánh xạ từ Client.

---

## File Cấu Hình Mẫu

* [configs/01-netplan.yaml](configs/01-netplan.yaml): File Netplan tĩnh mẫu.
* [configs/dhcpd.conf](configs/dhcpd.conf): File cấu hình DHCP Server mẫu.
* [configs/vhost-apache.conf](configs/vhost-apache.conf): File Virtual Hosts Apache2 mẫu.
* [configs/samba-share.conf](configs/samba-share.conf): Cấu hình chia sẻ Samba mẫu.
