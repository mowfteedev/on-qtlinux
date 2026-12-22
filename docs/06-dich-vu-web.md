# 06. Dịch Vụ Web (Apache2 Virtual Hosts)

Script: `bash sh/web.sh` (demo: `bash sh/web-demo.sh`)

*(Yêu cầu làm `dns.sh` trước để phân giải tên miền về `10.0.0.2`.)*

## [DC01]
```bash
sudo apt install -y apache2
sudo mkdir -p /var/www/googlehaui.com/{en,vn}
echo "<h1>Trang chu googlehaui.com</h1>" | sudo tee /var/www/googlehaui.com/index.html
echo "<h1>googlehaui.com - en</h1>" | sudo tee /var/www/googlehaui.com/en/index.html
echo "<h1>googlehaui.com - vn</h1>" | sudo tee /var/www/googlehaui.com/vn/index.html
sudo chown -R www-data:www-data /var/www/googlehaui.com
sudo chmod -R 755 /var/www/googlehaui.com
```

File `/etc/apache2/sites-available/googlehaui.com.conf`:
```apache
<VirtualHost *:80>
    ServerName googlehaui.com
    ServerAlias www.googlehaui.com
    DocumentRoot /var/www/googlehaui.com
    ErrorLog ${APACHE_LOG_DIR}/googlehaui.com_error.log
    CustomLog ${APACHE_LOG_DIR}/googlehaui.com_access.log combined
</VirtualHost>
```

Kích hoạt & kiểm tra:
```bash
sudo a2ensite googlehaui.com.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

## [CHECK - DC01]
```bash
systemctl is-active apache2
curl -s -H "Host: googlehaui.com" http://10.0.0.2
curl -s -H "Host: googlehaui.com" http://10.0.0.2/en/
curl -s -H "Host: googlehaui.com" http://10.0.0.2/vn/
```

## [CHECK - CLIENT2]
```bash
curl -s http://www.googlehaui.com
curl -s http://www.googlehaui.com/en/
curl -s http://www.googlehaui.com/vn/
```
