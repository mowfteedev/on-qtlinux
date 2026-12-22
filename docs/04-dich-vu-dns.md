# 04. Dịch Vụ DNS (`samba-tool dns`)

Script: `bash sh/dns.sh` (demo: `bash sh/dns-demo.sh`)

## [DC01]
```bash
sudo samba-tool dns zonecreate dc01.dhcnhn.com googlehaui.com -U administrator
sudo samba-tool dns add dc01.dhcnhn.com googlehaui.com www A 10.0.0.2 -U administrator
sudo samba-tool dns add dc01.dhcnhn.com googlehaui.com @ A 10.0.0.2 -U administrator

sudo samba-tool dns zonecreate dc01.dhcnhn.com 10.in-addr.arpa -U administrator
sudo samba-tool dns add dc01.dhcnhn.com 10.in-addr.arpa 2.0.0 PTR www.googlehaui.com -U administrator
```

### Cập nhật / xóa bản ghi (nếu đề yêu cầu)
```bash
sudo samba-tool dns update dc01.dhcnhn.com googlehaui.com www A 10.0.0.2 10.0.0.11 -U administrator
sudo samba-tool dns delete dc01.dhcnhn.com googlehaui.com www A 10.0.0.2 -U administrator
```

## [CHECK - DC01]
```bash
sudo samba-tool dns query dc01.dhcnhn.com googlehaui.com @ ALL -U administrator
sudo samba-tool dns query dc01.dhcnhn.com 10.in-addr.arpa @ ALL -U administrator
nslookup www.googlehaui.com
dig +short www.googlehaui.com
```

## [CHECK - CLIENT2]
```bash
nslookup www.googlehaui.com
```
