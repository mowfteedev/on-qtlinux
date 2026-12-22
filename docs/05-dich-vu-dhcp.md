# 05. Dịch Vụ DHCP (`isc-dhcp-server`)

Script: `bash sh/dhcp.sh` (demo: `bash sh/dhcp-demo.sh`)

Quy đổi thời gian thuê: `15m = 900`, `5m = 300`, `1.1d = 95040`, `1.5d = 129600`.

## [DC01]
```bash
sudo apt install -y isc-dhcp-server
sudo sed -i 's/^INTERFACESv4=.*/INTERFACESv4="ens33"/' /etc/default/isc-dhcp-server
```

File `/etc/dhcp/dhcpd.conf`:
```text
default-lease-time 900;
max-lease-time 95040;
authoritative;

subnet 10.0.0.0 netmask 255.0.0.0 {
    option routers 10.0.0.254;
    option subnet-mask 255.0.0.0;
    option domain-name "dhcnhn.com";
    option domain-name-servers 10.0.0.2;
    range 10.0.0.100 10.0.0.200;
}

# Tùy chọn: gán cứng theo MAC
host may-co-dinh {
    hardware ethernet 11:11:11:11:11:11;
    fixed-address 10.0.0.5;
}

# Tùy chọn: chặn cấp theo MAC
host may-bi-chan {
    hardware ethernet 22:22:22:22:22:22;
    deny booting;
}
```

Kiểm tra cú pháp & khởi động lại:
```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl restart isc-dhcp-server
```

## [CHECK - DC01]
```bash
grep '^INTERFACESv4=' /etc/default/isc-dhcp-server
cat /etc/dhcp/dhcpd.conf
systemctl is-active isc-dhcp-server
```

## [CHECK - CLIENT2]
```bash
sudo dhclient -r && sudo dhclient && ip -4 a
```
