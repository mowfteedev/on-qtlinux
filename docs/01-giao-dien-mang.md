# 01. Giao Diện Mạng (Netplan)

## `/etc/netplan/01-netcfg.yaml` (DC01)
Kiểm tra tên card bằng `ip -o link show`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 10.0.0.2/8
      routes:
        - to: default
          via: 10.0.0.254
      nameservers:
        addresses: [10.0.0.2, 8.8.8.8]
        search: [dhcnhn.com]
```

## Áp dụng & kiểm tra
```bash
sudo chmod 600 /etc/netplan/01-netcfg.yaml
sudo netplan apply
ip -4 a; ip r
ping -c 2 10.0.0.254
ping -c 2 8.8.8.8
```
