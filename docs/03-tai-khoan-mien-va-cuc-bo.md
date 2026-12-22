# 03. Quản Trị Tài Khoản Miền & Cục Bộ

## 1. Tài khoản miền (`samba-tool` trên DC01)
```bash
sudo samba-tool user create gv1 Giangvien1
sudo samba-tool user create sv1 Sinhvien1
sudo samba-tool group add gv
sudo samba-tool group addmembers gv gv1,gv2

# Thuộc tính nâng cao
sudo samba-tool user setexpiry sv2 --noexpiry
sudo samba-tool user setpassword sv1 --must-change-at-next-login
sudo samba-tool user disable sv4
sudo samba-tool user enable sv4

# Kiểm tra
sudo samba-tool user list
sudo samba-tool group list
sudo samba-tool group listmembers gv
```

## 2. Tài khoản cục bộ (Linux)
```bash
sudo addgroup gv
sudo addgroup sv
sudo adduser --disabled-password --gecos "" --ingroup gv gv1
echo "gv1:Giangvien1" | sudo chpasswd
sudo adduser --disabled-password --gecos "" --ingroup sv sv1
echo "sv1:Sinhvien1" | sudo chpasswd

# Kiểm tra
getent group gv sv
```
