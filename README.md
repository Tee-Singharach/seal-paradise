# Seal Paradise

เว็บแมวน้ำน่ารักหน้าเดียว — HTML/CSS/JS ล้วนๆ เสิร์ฟผ่าน Nginx

## โครงสร้างโปรเจกต์

```
seal-paradise/
├── index.html
├── style.css
├── script.js
├── images/
│   ├── Harbor.png      # hero + การ์ด Harbor
│   ├── Ringed.jpg
│   ├── Harp.jpg
│   ├── Ribbon.png
│   └── Bearded.png
└── README.md
```

## รูปภาพที่ต้องเตรียม

วางไฟล์ในโฟลเดอร์ `images/` ตามชื่อด้านล่าง (แนะนำ WebP ขนาด ~800×600 px, บีบอัด ~50–150 KB/รูป):

| ไฟล์ | ใช้ที่ |
|---|---|
| `Harbor.png` | แบนเนอร์หัวเว็บ + การ์ด Harbor |
| `Ringed.jpg` | การ์ดแมวน้ำ Ringed |
| `Harp.jpg` | การ์ดแมวน้ำ Harp |
| `Ribbon.png` | การ์ดแมวน้ำ Ribbon |
| `Bearded.png` | การ์ดแมวน้ำเครา |

## ทดสอบบนเครื่อง

เปิด `index.html` ในเบราว์เซอร์ หรือรัน local server:

```bash
python3 -m http.server 8080
# เปิด http://localhost:8080
```

## Deploy บน Ubuntu + Nginx

### 1. อัปโหลดไฟล์

```bash
sudo mkdir -p /var/www/seal-paradise
sudo cp -r index.html style.css script.js images/ /var/www/seal-paradise/
sudo chown -R www-data:www-data /var/www/seal-paradise
```

### 2. ตั้งค่า Nginx

สร้างไฟล์ `/etc/nginx/sites-available/seal-paradise`:

```nginx
server {
    listen 80;
    server_name your-domain.com;   # หรือ IP ของเซิร์ฟเวอร์

    root /var/www/seal-paradise;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~* \.(webp|jpg|png|css|js)$ {
        expires 7d;
    }
}
```

เปิดใช้งาน:

```bash
sudo ln -s /etc/nginx/sites-available/seal-paradise /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 3. SSL (ถ้ามี domain)

```bash
sudo certbot --nginx -d your-domain.com
```

## ทรัพยากรที่ใช้

เว็บ static นี้ไม่ต้องใช้ Node.js, Database หรือ Docker — Nginx เสิร์ฟไฟล์โดยตรง ใช้ RAM น้อยมาก เหมาะกับ VPS 1 GB
