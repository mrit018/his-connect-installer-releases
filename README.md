# HIS-Connect API Installer — Public Releases

พื้นที่ **public** สำหรับไฟล์โปรแกรม (`.exe`), หน้าเว็บดาวน์โหลด และช่องทางอัปเดตอัตโนมัติ
(ซอร์สโค้ดเป็น **private**)

- 🌐 เว็บไซต์ / ดาวน์โหลด: https://mrit018.github.io/his-connect-installer-releases/
- ⬇️ ดาวน์โหลดล่าสุด: https://github.com/mrit018/his-connect-installer-releases/releases/latest/download/HisConnectInstaller.exe
- 📦 Releases ทั้งหมด: https://github.com/mrit018/his-connect-installer-releases/releases

## 2 โหมดในโปรแกรมเดียว

1. **Windows (เครื่องนี้)** — ติดตั้ง/จัดการ HIS-Connect API บนเครื่อง Windows ด้วย Node.js + PM2 แบบเดิมทุกปุ่ม
2. **Linux (ระยะไกลผ่าน SSH)** — สั่งงานเครื่อง Linux ปลายทางผ่าน SSH (รหัสผ่าน หรือ Private Key)
   - ตรวจสภาพเครื่อง, ติดตั้ง Node.js 24 + Git + PM2 & Tools อัตโนมัติ (auto-detect `apt` / `dnf` / `yum`, รอ apt/dpkg lock)
   - `git clone` + `npm install` + อัปโหลด `config` (base64) + `pm2 start` + `pm2 save`
   - Auto-Start `systemd`, ใช้งานประจำ (Restart / git pull / pm2 save / pm2 kill / Delete / ทดสอบ `/his/alive`)
   - ดู Log ผ่าน SSH (`Logs ล่าสุด`, `Logs สด (CMD → SSH)`, `pm2 monit`) และ Copy REQUEST_KEY จากเครื่องปลายทาง
   - ต้องเป็น `root` หรือ user ที่ `sudo` ได้แบบไม่ถามรหัสผ่าน (NOPASSWD)

## ไฟล์ใน repo นี้

| ไฟล์ | หน้าที่ |
|---|---|
| `index.html` | หน้าเว็บแนะนำ + ปุ่มดาวน์โหลด (GitHub Pages) |
| `latest.json` | ข้อมูลเวอร์ชันล่าสุดสำหรับ auto-update (`version`, `download_url`, `sha256`, `size`, `notes`, `published_at`) |
| `screenshot.png`, `screenshot-linux.png`, `screenshot-windows.png`, `favicon.ico` | สื่อสำหรับหน้าเว็บ |
| GitHub Releases (tag `vX.Y.Z`) | ไฟล์ `HisConnectInstaller.exe` และ `latest.json` ของเวอร์ชันนั้น |

## ระบบอัปเดตอัตโนมัติ

ตัวโปรแกรมจะอ่าน `latest.json` (ช่องทางหลัก: GitHub API contents, fallback: raw.githubusercontent.com)
ทุกครั้งที่เปิดใช้งาน ถ้าพบเวอร์ชันใหม่กว่าจะแสดงปุ่ม **อัปเดตเลย** บนแถบด้านบนของโปรแกรม
ดาวน์โหลด `.exe` จาก `download_url` ตรวจขนาด + SHA-256 แล้วสลับไฟล์และเปิดเวอร์ชันใหม่ให้อัตโนมัติ

### ขั้นตอนปล่อยเวอร์ชันใหม่ (สำหรับผู้ดูแล)

1. แก้ `version` ใน `Cargo.toml` ของ private source repo แล้ว `cargo build --release`
2. สร้าง GitHub Release tag `vX.Y.Z` และอัปโหลด `HisConnectInstaller.exe` (+ `latest.json`)
3. อัปเดต `latest.json` บน branch `main` (`version`, `download_url`, `sha256`, `size`, `notes`, `published_at`)
4. อัปเดต `index.html` ถ้ามีฟีเจอร์ใหม่ (เว็บโหลดเวอร์ชัน/ขนาด/SHA-256 จาก `latest.json` อัตโนมัติอยู่แล้ว)

> ตรวจ SHA-256 ของไฟล์ที่ปล่อย:
> `Get-FileHash .\HisConnectInstaller.exe -Algorithm SHA256`
