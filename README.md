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

## CI/CD — GitHub Actions (Auto Deploy)

ใช้ 2 branch:

| Branch | หน้าที่ | Deploy ขึ้นเว็บ? |
|---|---|---|
| `develop` | แก้โค้ด / ทดสอบ | ไม่ — เช็คไฟล์อย่างเดียว (CI) |
| `main` | โค้ดพร้อมขึ้นเว็บจริง | ใช่ — เช็คไฟล์ + deploy (CI/CD) |

```
develop → push → เช็คไฟล์ ✅ (เว็บยังไม่เปลี่ยน)
main    → push → เช็คไฟล์ ✅ → git pull บน VPS ✅ (เว็บอัปเดต)
```

### วิธีใช้งาน develop + main

```bash
# 1. สร้าง branch develop (ครั้งเดียว)
git checkout -b develop
git push -u origin develop

# 2. แก้โค้ดบน develop แล้ว push ทดสอบ
git add .
git commit -m "ทดสอบแก้ไข"
git push origin develop
# → ไปดู Actions จะเห็นแค่ "Verify site files" ผ่าน ไม่ deploy

# 3. พอพร้อมขึ้นเว็บจริง → merge เข้า main
git checkout main
git merge develop
git push origin main
# → Actions จะเช็คไฟล์ + deploy ขึ้น VPS อัตโนมัติ
```

ทุกครั้งที่ push ขึ้น branch `main` จะ deploy อัตโนมัติไปที่ VPS

### 1. เตรียมเซิร์ฟเวอร์ (ครั้งเดียว)

```bash
# ลบไฟล์เก่า (ถ้า copy มือไว้) แล้ว clone แทน
sudo rm -rf /var/www/seal-paradise
sudo git clone https://github.com/Tee-Singharach/seal-paradise.git /var/www/seal-paradise
sudo chown -R $USER:$USER /var/www/seal-paradise
```

ถ้า repo เป็น private ให้สร้าง Deploy Key บน GitHub แล้วใส่ในเซิร์ฟเวอร์

### 2. สร้าง SSH Key สำหรับ GitHub Actions

บนเครื่อง local หรือเซิร์ฟเวอร์:

```bash
ssh-keygen -t ed25519 -C "github-actions" -f ~/.ssh/github_actions -N ""
```

- ใส่ **public key** (`github_actions.pub`) ในเซิร์ฟเวอร์:

```bash
cat github_actions.pub >> ~/.ssh/authorized_keys
```

- ใส่ **private key** (`github_actions`) ใน GitHub Secrets

### 3. ตั้ง GitHub Secrets

ไปที่ repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret | ค่า | ตัวอย่าง |
|---|---|---|
| `VPS_HOST` | IP หรือ domain ของเซิร์ฟเวอร์ | `123.45.67.89` |
| `VPS_USER` | username SSH | `ubuntu` |
| `VPS_SSH_KEY` | private key ทั้งไฟล์ | เนื้อหาใน `github_actions` |

### 4. ทดสอบ

```bash
git add .
git commit -m "update site"
git push origin main
```

ไปดูที่ repo → **Actions** ควรเห็น workflow รันสำเร็จ (เขียว)

### หมายเหตุ

- เว็บ static ไม่ต้อง `reload nginx` หลัง `git pull` — Nginx อ่านไฟล์จาก disk ทันที
- ถ้าเปลี่ยน path บนเซิร์ฟเวอร์ แก้ใน `.github/workflows/deploy.yml`
