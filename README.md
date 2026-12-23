# HIS-Connect API Installer — Public Releases

พื้นที่ **public** สำหรับไฟล์โปรแกรม (`.exe`), หน้าเว็บดาวน์โหลด และช่องทางอัปเดตอัตโนมัติ
(ซอร์สโค้ดเป็น **private**)

- 🌐 เว็บไซต์ / ดาวน์โหลด: https://mrit018.github.io/his-connect-installer-releases/
- ⬇️ ดาวน์โหลดล่าสุด: https://github.com/mrit018/his-connect-installer-releases/releases/latest/download/HisConnectInstaller.exe
- 📦 Releases ทั้งหมด: https://github.com/mrit018/his-connect-installer-releases/releases

## ไฟล์ใน repo นี้

| ไฟล์ | หน้าที่ |
|---|---|
| `index.html` | หน้าเว็บแนะนำ + ปุ่มดาวน์โหลด (GitHub Pages) |
| `latest.json` | ข้อมูลเวอร์ชันล่าสุดสำหรับระบบ auto-update ในตัวโปรแกรม (`version`, `download_url`, `sha256`, `size`, `notes`, `published_at`) |
| `screenshot.png`, `favicon.ico` | สื่อสำหรับหน้าเว็บ |
| GitHub Releases (tag `vX.Y.Z`) | ไฟล์ `HisConnectInstaller.exe` และ `latest.json` ของเวอร์ชันนั้น |

## ระบบอัปเดตอัตโนมัติ

ตัวโปรแกรมจะอ่าน `latest.json` จาก
`https://raw.githubusercontent.com/mrit018/his-connect-installer-releases/main/latest.json`
ทุกครั้งที่เปิดใช้งาน ถ้าพบเวอร์ชันใหม่กว่าจะแสดงปุ่ม **อัปเดตเลย** บนแถบด้านบนของโปรแกรม
ดาวน์โหลด `.exe` จาก `download_url` ตรวจขนาด + SHA-256 แล้วสลับไฟล์และเปิดเวอร์ชันใหม่ให้อัตโนมัติ

### ขั้นตอนปล่อยเวอร์ชันใหม่ (สำหรับผู้ดูแล)

1. แก้ `version` ใน `Cargo.toml` ของ private source repo แล้ว build release
2. สร้าง GitHub Release tag `vX.Y.Z` และอัปโหลด `HisConnectInstaller.exe`
3. อัปเดต `latest.json` ใน repo นี้ (`version`, `download_url`, `sha256`, `size`, `notes`, `published_at`)
4. อัปเดต `download_url` ในหน้าเว็บ (โหลดจาก `latest.json` อัตโนมัติอยู่แล้ว)

> ตรวจ SHA-256 ของไฟล์ที่ปล่อย:
> `Get-FileHash .\HisConnectInstaller.exe -Algorithm SHA256`
