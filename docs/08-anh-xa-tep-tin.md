# 08. Chia Sẻ & Ánh Xạ Samba

## [DC01]
Thêm vào cuối `/etc/samba/smb.conf`:
```ini
[share]
   comment = Thu muc chia se chung cho GV va SV
   path = /srv/share
   read only = no
   browsable = yes
   guest ok = yes
   create mask = 0775
   directory mask = 0775
```

```bash
sudo systemctl restart samba-ad-dc
```

## [CLIENT2]
```bash
sudo mkdir -p /mnt/share
sudo mount //10.0.0.2/share /mnt/share -o user=administrator,pass=Dhcnhn1
```

## [CHECK - CLIENT2]
```bash
ls -la /mnt/share
df -h | grep share
```

Hủy mount:
```bash
sudo umount //10.0.0.2/share -vA
```
