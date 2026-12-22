# 07. Phân Quyền & Sở Hữu (`/srv/share`)

Script: `bash sh/perm.sh` (demo: `bash sh/perm-demo.sh`)

## Mode 1: User cục bộ + `chown`
```bash
sudo addgroup gv
sudo addgroup sv
sudo adduser --disabled-password --gecos "" --ingroup gv gv1
echo "gv1:Giangvien1" | sudo chpasswd
sudo adduser --disabled-password --gecos "" --ingroup gv gv2
echo "gv2:Giangvien2" | sudo chpasswd
sudo adduser --disabled-password --gecos "" --ingroup sv sv1
echo "sv1:Sinhvien1" | sudo chpasswd
sudo adduser --disabled-password --gecos "" --ingroup sv sv2
echo "sv2:Sinhvien2" | sudo chpasswd

sudo mkdir -p /srv/share/GV /srv/share/SV
echo "Tai lieu GV" | sudo tee /srv/share/GV/gv.txt >/dev/null
echo "Tai lieu SV" | sudo tee /srv/share/SV/sv.txt >/dev/null

sudo chown -R gv1:gv /srv/share/GV && sudo chmod 770 /srv/share/GV
sudo chown -R sv1:sv /srv/share/SV && sudo chmod 770 /srv/share/SV
```

## Mode 2: Ma trận `chmod` octal
| Đường dẫn | Octal | Symbolic |
| :--- | :--- | :--- |
| `/srv/share` | `765` | `rwx rw- r-x` |
| `/srv/share/gv` | `750` | `rwx r-x ---` |
| `/srv/share/gv/gv.txt` | `755` | `rwx r-x r-x` |
| `/srv/share/sv` (`-R`) | `671` | `rw- rwx --x` |

```bash
sudo mkdir -p /srv/share/gv /srv/share/sv
echo "Tai lieu GV" | sudo tee /srv/share/gv/gv.txt >/dev/null
echo "Tai lieu SV" | sudo tee /srv/share/sv/sv.txt >/dev/null
sudo chmod 765 /srv/share
sudo chmod 750 /srv/share/gv
sudo chmod 755 /srv/share/gv/gv.txt
sudo chmod -R 671 /srv/share/sv
```

## [CHECK - DC01]
```bash
getent group gv sv                                    # Mode 1
ls -ld /srv/share /srv/share/gv /srv/share/sv
ls -l /srv/share/gv/gv.txt /srv/share/sv/sv.txt
```
