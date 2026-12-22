# 02. Tham Gia Miền (Join Domain)

Script: `bash sh/join.sh` (demo: `bash sh/join-demo.sh`)

## [DC01]
```bash
command -v samba-tool && systemctl is-active samba-ad-dc
sudo samba-tool user create gv1 Giangvien1
sudo samba-tool user create gv2 Giangvien2
sudo samba-tool user create sv1 Sinhvien1
sudo samba-tool user create sv2 Sinhvien2
sudo samba-tool group add gv
sudo samba-tool group add sv
sudo samba-tool group addmembers gv gv1
sudo samba-tool group addmembers gv gv2
sudo samba-tool group addmembers sv sv1
sudo samba-tool group addmembers sv sv2
```

## [CHECK - DC01]
```bash
sudo samba-tool group listmembers gv
sudo samba-tool group listmembers sv
```

## [CLIENT2]
*(Đảm bảo Client2 đã cấu hình Netplan trỏ DNS về `10.0.0.2` và `ping -c 2 dhcnhn.com` thông)*
```bash
sudo apt install -y sssd sssd-tools realmd adcli
echo "session optional pam_mkhomedir.so skel=/etc/skel umask=0077" | sudo tee -a /etc/pam.d/common-session
echo "* ; * ; * ; Al0000-2400 ; domain users" | sudo tee -a /etc/security/group.conf
sudo realm -v join dhcnhn.com -U administrator
```

## [CHECK - CLIENT2]
```bash
realm list
id gv1@dhcnhn.com
```
