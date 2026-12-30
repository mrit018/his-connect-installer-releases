# HIS-Connect API Installer — Public Releases

พื้นที่ **public** สำหรับไฟล์โปรแกรม (`.exe`), หน้าเว็บดาวน์โหลด คู่มือการติดตั้ง และช่องทางอัปเดตอัตโนมัติ
(ซอร์สโค้ดเป็น **private**)

- 🌐 เว็บไซต์ / ดาวน์โหลด: https://mrit018.github.io/his-connect-installer-releases/
- 📖 คู่มือการติดตั้ง (เว็บ): https://mrit018.github.io/his-connect-installer-releases/#install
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

---

## 📖 คู่มือการติดตั้ง

ใช้ไฟล์ `HisConnectInstaller.exe` เดียวกันทั้งสองโหมด — ทำตามขั้นตอนของโหมดที่ต้องการ

### สิ่งที่ต้องเตรียม

| | สิ่งที่ต้องมี |
|---|---|
| **ทุกโหมด** | Windows 10/11 (x64) · ดาวน์โหลด `.exe` แล้วดับเบิลคลิกได้เลย **ไม่ต้องติดตั้ง .NET Runtime** · อินเทอร์เน็ตสำหรับตรวจอัปเดตจาก GitHub · ถ้า SmartScreen เตือน (ไฟล์ไม่มี digital signature) → **More info → Run anyway** |
| **โหมด Windows** | **Node.js v24 ขึ้นไป** + npm และ **Git for Windows** (โปรแกรมตรวจให้ แต่ไม่ได้รับติดตั้งให้) · อินเทอร์เน็ตให้ `git clone` / `npm install` · สิทธิ์ Administrator (UAC) สำหรับ Firewall / Auto-Start / `npm -g` · ไฟล์ config เดิมของ HIS-Connect (ถ้ามี) หรือใช้ `config.example` ใน repo |
| **โหมด Linux (SSH)** | Ubuntu/Debian (`apt`) หรือ CentOS/RHEL/Rocky/Alma (`dnf`/`yum`) · เปิด SSH และรู้ **Host/IP · Port · User** + รหัสผ่าน หรือ Private Key (Ed25519/RSA) · เป็น `root` หรือ `sudo` แบบไม่ถามรหัสผ่าน (NOPASSWD) · อินเทอร์เน็ตบนเครื่องปลายทาง (NodeSource, GitHub, npm) |

> **ไม่ต้องติดตั้งโปรแกรมนี้บนเครื่อง Linux** — โปรแกรมบน Windows จะล็อกอิน SSH ไปสั่งงานให้ทั้งหมด และ**ไม่บันทึกรหัสผ่าน SSH ลงไฟล์** (เก็บในหน่วยความจำเท่านั้น)

### 1) ดาวน์โหลดและเปิดโปรแกรม

1. **ดาวน์โหลด** จากปุ่มในหน้าเว็บ หรือลิงก์ตรง  
   `https://github.com/mrit018/his-connect-installer-releases/releases/latest/download/HisConnectInstaller.exe`
2. **ตรวจ SHA-256 (แนะนำ)** — เปิด PowerShell แล้วรัน  
   `Get-FileHash .\HisConnectInstaller.exe -Algorithm SHA256`  
   ค่าแฮชต้องตรงกับที่แสดงในกล่องดาวน์โหลดของหน้าเว็บ หรือไฟล์ `latest.json`
3. **วางไฟล์ในโฟลเดอร์ที่เขียนได้** เช่น `C:\Tools\HisConnectInstaller\` แล้วดับเบิลคลิกเปิดโปรแกรม
4. **อัปเดตอัตโนมัติทันที** — แถบหัวโปรแกรมแสดงเลขเวอร์ชันและเช็ก `latest.json` จาก GitHub ทุกครั้งที่เปิด ถ้ามีรุ่นใหม่จะ**ดาวน์โหลด + ติดตั้ง + เปิดเวอร์ชันใหม่ให้เองทันที ไม่ต้องกดปุ่ม**

### 2) โหมด 1: Windows (เครื่องนี้)

สลับโหมดที่แถบ **“โหมดติดตั้ง”** ด้านบนสุดเป็น **Windows (เครื่องนี้)**

#### ขั้นที่ 1 — ตั้งค่าตำแหน่งติดตั้ง & config (ทำครั้งแรกครั้งเดียว)

1. **เลือกไดรฟ์ติดตั้ง** — ค่าเริ่มต้น `<ไดรฟ์>\api\his_connect` (ไม่ต้องลง isdb) หรือกด **เลือกโฟลเดอร์...** เพื่อกำหนดตำแหน่งเอง
2. **นำเข้าไฟล์ config เก่า (ถ้ามี)** — กด **เลือก config เก่า...** ชี้ไฟล์ config เดิม (เว้นว่างได้ถ้ามี `config` ในโฟลเดอร์แล้ว หรือใช้ `config.example` ของ repo)
3. **ตั้งค่า PM2 / SSL** — กรอก PM2 Name, Instances (-i) 1–16, พอร์ต และติ๊ก **HTTPS (SSL_ENABLE=1)** ถ้าใช้ SSL
4. **ตรวจ config (เทียบกับ `config.sample`)** — กด **ตรวจ config** เพื่อเช็ก `REQUEST_KEY`, `PM2_NAME`, `SSL_ENABLE`, พอร์ต และลบ UTF-8 BOM (สำรองเป็น `config.bak` ก่อนแก้) + **ตรวจเทียบกับไฟล์ตัวอย่าง** ดูรายละเอียดที่หัวข้อ “ตรวจ config เทียบกับ config.sample” ด้านล่าง · แก้ไขค่าในไฟล์ด้วยปุ่ม **แก้ config** (Notepad)
5. **คัดลอกไฟล์ SSL (เฉพาะโหมด HTTPS)** — กด **คัดลอกไฟล์ SSL** เพื่อคัดลอก certificate/key ไปไว้ที่ `public\ssl` (ถามยืนยันก่อนเขียนทับ)

#### ขั้นที่ 2 — ติดตั้งครั้งแรก (ทำครั้งเดียวต่อเครื่อง) กดเรียง 1 → 2 → 3 → 4

1. **1) ตรวจระบบ (Node/Git/PM2)** — ตรวจ Node.js (ต้อง ≥ v24), npm, Git, PM2  
   ถ้าไม่ครบให้ติดตั้ง Node.js 24 จาก [nodejs.org](https://nodejs.org) และ Git จาก [git-scm.com](https://git-scm.com) ก่อน
2. **2) ลง PM2 & Tools (Global)** — `npm install -g pm2 nodemon typescript ts-node` (ขอสิทธิ์ Administrator ผ่าน UAC)
3. **3) ติดตั้ง / เริ่มใช้งาน** — `git clone https://github.com/superpck/his-connect` → `npm install` → จัดการ `config` → `pm2 delete` ตัวเดิม → `pm2 start app/app.js -i N --name <PM2 Name>` → `pm2 save`
4. **4) ตั้ง Auto-Start Windows** — `pm2-windows-startup` + `pm2-startup install`
5. **เปิด Firewall (ครั้งเดียว)** — เพิ่มกฎ Windows Firewall ตามพอร์ตในช่อง “พอร์ต” (ขอสิทธิ์ Administrator ผ่าน UAC)

> **สำคัญ:** ถ้าโปรแกรมสร้าง `config` จาก `config.example` / `config.default` ให้แก้ค่าเชื่อมต่อฐานข้อมูล HIS และ `REQUEST_KEY` ให้ครบก่อน (ข้ามส่วน `[ISDB]` ได้) แล้วกด **3) ติดตั้ง / เริ่มใช้งาน** อีกครั้ง

#### ขั้นที่ 3 — ใช้งานประจำ (ทำทุกครั้ง)

- **เริ่ม / Restart** — `pm2 restart <PM2 Name>` ใช้หลังแก้ config หรืออัปเดตโค้ด
- **อัปเดต (git pull)** — ดึงโค้ดใหม่ + `npm install` (ถ้าติ๊ก “รัน npm install ตอนอัปเดต”) แล้ว restart ให้อัตโนมัติ
- **สถานะ (pm2 status)** · **ทดสอบ /his/alive** · **pm2 save**
- **Copy API URL** / **Copy REQUEST_KEY** — คัดลอกไปตั้งค่า nRefer / PHER+ (ค่า REQUEST_KEY ไม่แสดงบนจอ)
- **ระวัง:** **ลบ Service (Delete)** และ **หยุดทั้งหมด (pm2 kill)** — มีกล่องยืนยันก่อนทุกครั้ง

#### ขั้นที่ 4 — ดู Log & ตรวจสอบ

ปุ่มอยู่หัวแผง Log ด้านล่าง: **Logs ล่าสุด** · **Logs สด (CMD)** · **pm2 monit** · **ล้าง Log หน้าจอ** — ทุกปุ่มมี tooltip อธิบายการทำงาน

### 3) โหมด 2: Linux (ระยะไกลผ่าน SSH)

สลับโหมดที่แถบ **“โหมดติดตั้ง”** ด้านบนสุดเป็น **Linux (ระยะไกลผ่าน SSH)**

#### ขั้นที่ 1 — ตั้งค่าการเชื่อมต่อ SSH & config (ทำครั้งแรกครั้งเดียว)

1. **กรอก Host / IP · Port · SSH User** — เช่น `192.168.1.50` · `22` · `ubuntu` (หรือ `root`)
2. **เลือกวิธียืนยันตัวตน** — **รหัสผ่าน** (เก็บในหน่วยความจำเท่านั้น ไม่บันทึกลงไฟล์) หรือ **Private Key** → กด **เลือกไฟล์...** ชี้ private key (Ed25519/RSA) + ใส่ Passphrase ถ้ามี
3. **กำหนดโฟลเดอร์ปลายทาง** — absolute path เช่น `/opt/his_connect` แล้วกด **ทดสอบเชื่อมต่อ SSH**
4. **เตรียมไฟล์ config (อัปโหลด)** — กด **เลือก config เก่า...** ชี้ไฟล์ในเครื่องนี้ → **แก้ config** / **ตรวจ config** (ตรวจเทียบกับ `config.sample` เช่นเดียวกับโหมด Windows) ได้ก่อนอัปโหลด ระบบจะอัปโหลดเป็น `<โฟลเดอร์ปลายทาง>/config` (เว้นว่าง = ใช้ไฟล์บนเซิร์ฟเวอร์)
5. **ตั้งค่า PM2 / SSL** — PM2 Name · Instances (-i) 1–16 · พอร์ต · HTTPS (SSL_ENABLE=1)

#### ขั้นที่ 2 — ติดตั้งครั้งแรกบน Linux (ทำครั้งเดียวต่อเครื่อง) กดเรียง 1 → 2 → 3 → 4

1. **1) ตรวจระบบปลายทาง (SSH)** — ตรวจ OS, package manager, Node.js, Git, PM2, สิทธิ์ sudo, ดิสก์ และ RAM
2. **2) ลง Node 24 / Git / PM2 & Tools** — ติดตั้ง curl/git/build tools + **Node.js 24 (NodeSource)** + `npm i -g pm2 nodemon typescript ts-node` รองรับ `apt-get` / `dnf` / `yum` และ**รอ apt/dpkg lock** (unattended-upgrades) ให้อัตโนมัติ
3. **3) ติดตั้ง / เริ่มใช้งาน** — `mkdir` + `chown` → `git clone https://github.com/superpck/his-connect` → `npm install` → อัปโหลด `config` (base64) หรือ fallback `config.txt`/`config.example`/`config.default` → ตรวจ `app/app.js` → `pm2 delete` ตัวเดิม → `pm2 start app/app.js -i N --name <PM2 Name>` → `pm2 save`
4. **4) ตั้ง Auto-Start (systemd)** — `pm2 startup systemd` + `pm2 save` ให้ PM2 เริ่มเองหลังเปิดเครื่อง Linux

> **สำคัญ:** ถ้ายังไม่มีไฟล์ config บนเครื่องปลายทาง โปรแกรมจะคัดลอกจาก `config.example` / `config.default` ไว้ให้แล้วหยุดรอ — แก้ค่า DB / `REQUEST_KEY` ใน `<โฟลเดอร์ปลายทาง>/config` บนเซิร์ฟเวอร์ (เช่น `sudo nano /opt/his_connect/config`) หรือแก้ไฟล์ในเครื่องนี้แล้วเลือกอัปโหลดใหม่ จากนั้นกด **เริ่ม / Restart**
>
> ต้องเป็น `root` หรือ user ที่ `sudo` ได้แบบไม่ถามรหัสผ่าน (NOPASSWD) — ทดสอบด้วย `sudo -n true` · ถ้าใช้ user ปกติสามารถตั้งสิทธิ์ได้ด้วย  
> `echo "$USER ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/hisconnect && sudo chmod 440 /etc/sudoers.d/hisconnect`

#### ขั้นที่ 3 — ใช้งานประจำบน Linux (ทำทุกครั้ง)

- **เริ่ม / Restart** · **อัปเดต (git pull)** (+ ติ๊ก “รัน npm install ตอนอัปเดต”) · **สถานะ (pm2 status)** · **pm2 save**
- **ทดสอบ /his/alive** — เรียก `http(s)://<Host>:<พอร์ต>/his/alive` จากเครื่องนี้ไปยังเครื่อง Linux  
  (ต้องเปิดพอร์ตฝั่ง Linux ด้วย เช่น `sudo ufw allow <พอร์ต>/tcp` หรือ `sudo firewall-cmd --add-port=<พอร์ต>/tcp --permanent && sudo firewall-cmd --reload`)
- **Copy API URL** / **Copy REQUEST_KEY** — ดึงค่า `REQUEST_KEY` จาก config บนเครื่องปลายทางผ่าน SSH แล้วคัดลอกลง Clipboard (ไม่แสดงบนจอ)
- **ระวัง:** **ลบ Service (Delete)** และ **หยุดทั้งหมด (pm2 kill)** — ถามยืนยันก่อนทุกครั้ง

#### ขั้นที่ 4 — ดู Log & ตรวจสอบ

- **Logs ล่าสุด** — `pm2 logs <PM2 Name> --nostream --lines 150` ผ่าน SSH
- **Logs สด (CMD)** / **pm2 monit** — เปิดหน้าต่าง `ssh.exe -tt` ไปรันคำสั่งบนเครื่องปลายทาง (โหมดรหัสผ่านให้พิมพ์รหัสในหน้าต่าง SSH)
- **ล้าง Log หน้าจอ**

### 4) ตรวจสอบหลังติดตั้ง (ทั้ง 2 โหมด)

- [ ] **pm2 status** แสดง service ชื่อ `<PM2 Name>` สถานะ online
- [ ] **ทดสอบ /his/alive** ผ่าน — API ตอบกลับจากพอร์ตที่ตั้งไว้
- [ ] เปิดจากเครื่องอื่นในวง LAN ได้: `http://<IP>:<พอร์ต>/his/alive` (Windows เพิ่มกฎ Firewall แล้ว · Linux เปิดพอร์ตใน ufw/firewalld แล้ว)
- [ ] **Copy API URL** + **Copy REQUEST_KEY** ไปตั้งค่า nRefer / PHER+ เรียบร้อย
- [ ] ตั้ง Auto-Start แล้ว (Windows ข้อ 4 · Linux ข้อ 4) และกด **pm2 save** ล่าสุด
- [ ] ถ้าใช้ HTTPS: มีไฟล์ SSL ใน `public\ssl` และ `SSL_ENABLE=1` ใน config

### ตรวจ config เทียบกับ `config.sample` (v1.2.3)

ทุกครั้งที่กด **ตรวจ config** (ทั้งโหมด Windows และโหมด Linux) และตอนกด **ติดตั้ง / เริ่มใช้งาน** โปรแกรมจะตรวจ `config` เทียบกับไฟล์ตัวอย่าง:

- **หาไฟล์ตัวอย่างจาก:** `config.sample` → `config.example` → `config.default` ในโฟลเดอร์เดียวกับ `config` ก่อน ถ้าไม่มีจะใช้ `config.sample` ที่ฝังในตัวโปรแกรม (คีย์เดียวกับ `config.example` ของ superpck/his-connect)
- **แจ้งเตือน (ข้อควรระวัง):**
  - คีย์จำเป็นที่ขาด หรือมีแต่เว้นว่าง — `HOSPCODE`, `HIS_PROVIDER`, `HIS_DB_CLIENT`, `HIS_DB_HOST`, `HIS_DB_PORT`, `HIS_DB_NAME`, `HIS_DB_USER`, `HIS_DB_PASSWORD` (ส่วน `REQUEST_KEY` ตรวจอยู่แล้ว)
  - ค่าที่ยังเป็นค่าตัวอย่างจาก `config.sample` เช่น `HOSPCODE=00000`, `HIS_DB_USER=user`, `HIS_DB_PASSWORD=password`, `REQUEST_KEY`/`SECRET_KEY`/`MOPH_ERP_APIKEY`/`MOPH_ERP_SECRETKEY` ที่ยังเป็นข้อความตัวอย่าง (มีคำว่า “กรุณา” หรือ “ใส่อะไรก็ได้”)
  - ยังไม่ได้ตั้งค่า API Key จริง — ต้องระบุ `NREFER_APIKEY` หรือ `MOPH_ERP_APIKEY` (ระบบจะไม่ยอมเริ่มทำงานถ้าไม่มี)
  - `HOSPCODE` ต้องมี 5 หรือ 9 หลัก
  - `HIS_DB_CLIENT` ต้องเป็น `mysql`, `mysql2`, `pg`, `mssql` หรือ `oracledb`
- **ข้อมูลเพิ่มเติม:** คีย์ในไฟล์ตัวอย่างที่ไม่มีใน config, คีย์ที่เว้นว่าง, คีย์ใน config ที่ไม่มีในไฟล์ตัวอย่าง (เช่น `NREFER_APIKEY`, `NODE_ORACLEDB_DRIVER_MODE` — ตรวจสอบว่าเป็นคีย์ที่ระบบรองรับ)

> หมายเหตุ: ค่า `REQUEST_KEY`/`SECRET_KEY` ที่ห่อด้วย `<...>` เช่น `<0011285001128500>` ถือเป็นค่าจริง (ไม่ถูกเตือนเป็นค่าตัวอย่าง) — จะเตือนเฉพาะค่าที่ตรงกับข้อความตัวอย่างเท่านั้น

### 5) อัปเดตโปรแกรม

ทุกครั้งที่เปิดโปรแกรม ระบบจะตรวจหาอัปเดตจาก GitHub ให้ทันที — ถ้ามีรุ่นใหม่จะขึ้น **“มีเวอร์ชันใหม่ vX.Y.Z — ระบบจะอัปเดตอัตโนมัติ”** แล้ว**ดาวน์โหลด + ตรวจขนาดและ SHA-256 + สลับไฟล์ + เปิดเวอร์ชันใหม่ให้เองทันทีโดยไม่ต้องกดปุ่ม “อัปเดตเลย”** (ถ้ากำลังทำงานอยู่จะรอจนงานนั้นเสร็จก่อน) ดูหัวข้อ “ระบบอัปเดตอัตโนมัติ” ด้านล่าง หรือดาวน์โหลด `.exe` ใหม่จากหน้าเว็บได้ทุกเมื่อ

### 6) แก้ปัญหาเบื้องต้น

- **เปิดโปรแกรมแล้ว Windows SmartScreen เตือน** — ไฟล์ยังไม่ได้ลง digital signature → คลิก **More info → Run anyway** (ควรตรวจ SHA-256 ให้ตรงกับหน้าเว็บก่อนใช้งาน)
- **ตรวจระบบแล้วไม่พบ Node.js หรือ Node ต่ำกว่า v24** — ติดตั้ง Node.js v24 (LTS) จาก nodejs.org และ Git for Windows จาก git-scm.com แล้วเปิดโปรแกรมใหม่ / กดตรวจอีกครั้ง
- **ปุ่มติดตั้งค้างที่ “รอ apt/dpkg lock” (โหมด Linux)** — มี unattended-upgrades กำลังทำงานอยู่ สคริปต์จะรอจนล็อกว่างแล้วติดตั้งต่อให้เอง อาจใช้เวลาหลายนาที
- **ขึ้น “ต้องเป็น root หรือ sudo NOPASSWD”** — ใช้ user `root` หรือตั้งสิทธิ์ sudo แบบไม่ถามรหัสผ่านก่อน (คำสั่งอยู่ด้านบน)
- **ขึ้น “ไม่พบไฟล์ config” / “ยังไม่มีไฟล์ config”** — Windows: เลือกไฟล์ config ในช่อง “ไฟล์ config เก่า” แล้วกด **3) ติดตั้ง / เริ่มใช้งาน** อีกครั้ง · Linux: แก้ `<โฟลเดอร์ปลายทาง>/config` บนเซิร์ฟเวอร์ (DB / REQUEST_KEY) แล้วกด **เริ่ม / Restart**
- **ตรวจ config ขึ้นว่าขาดคีย์ / ค่ายังเป็นค่าตัวอย่างจาก config.sample** — เปิด `config.sample` / `config.example` เทียบแล้วเพิ่มคีย์ที่ขาด หรือคัดลอกค่าจริงแทนค่าตัวอย่าง: ตั้ง `HOSPCODE` เป็นรหัสโรงพยาบาลจริง 5 หรือ 9 หลัก, ตั้งค่า `HIS_DB_*` ให้เป็นฐานข้อมูลจริง, ตั้ง API Key จริงที่ `NREFER_APIKEY` หรือ `MOPH_ERP_APIKEY` และตรวจว่า `HIS_DB_CLIENT` เป็นค่าที่รองรับ
- **ทดสอบ /his/alive ไม่ผ่าน** — ตรวจ **สถานะ (pm2 status)** และ **Logs ล่าสุด** · ตรวจว่า config ตั้งพอร์ต / REQUEST_KEY / SSL ถูกต้อง · ตรวจว่าเปิดพอร์ตใน Firewall แล้ว (Windows Firewall / ufw / firewalld) · โหมด HTTPS ต้องมีไฟล์ SSL ใน `public\ssl`
- **อัปเดตโปรแกรมไม่สำเร็จ / อยากอัปเดตใหม่ทันที** — ระบบอัปเดตอัตโนมัติทันทีเมื่อเปิดโปรแกรม ถ้าดาวน์โหลดไม่สำเร็จให้ตรวจอินเทอร์เน็ตแล้วกด **ลองใหม่** / **ตรวจอีกครั้ง** หรือดาวน์โหลด `HisConnectInstaller.exe` รุ่นใหม่จากหน้าเว็บไปวางทับไฟล์เดิม

---

### แดชบอร์ดบริการ (v1.3.0)

ส่วน **“0) แดชบอร์ดบริการ”** ด้านบนสุดของโปรแกรม (ใช้ได้ทั้งโหมด Windows และ Linux ผ่าน SSH · รีเฟรชอัตโนมัติทุก 10 วินาที หรือกด **รีเฟรช** เอง):

- **แถบสถานะ + ปุ่มควบคุม:** `● บริการกำลังทำงาน` / `■ บริการหยุดอยู่` พร้อมเวลาเริ่มและ uptime · ปุ่ม **เริ่มบริการใหม่** (`pm2 restart`), **หยุดบริการ** (`pm2 stop` — ถามยืนยันก่อน), **เริ่มบริการ** (`pm2 start` เมื่อหยุดอยู่), **ทดสอบบริการ** (เรียก `/his/alive` + แสดง URL สำหรับ nRefer/PHER+)
- **รายละเอียด ▾ (แสดง/ซ่อน):**
  - การ์ด **บริการ** — API URL, เวอร์ชัน/ชื่อบริการ/Runtime (จาก `GET /` ของ API), PM2 Name/สถานะ/PID/Restart สะสม/RAM/CPU
  - การ์ด **ฐานข้อมูล HIS** — อ่านจาก `config`: HOSPCODE, HIS_PROVIDER, DB client @ host:port/ชื่อฐานข้อมูล, ผู้ใช้, charset, query timeout (**ไม่แสดงรหัสผ่าน**)
  - การ์ด **ตรวจสอบ API** — ผล `/his/alive` และเวลาเริ่มทำงานของ API
  - ตาราง **งานส่งข้อมูล** — งานอัตโนมัติใน HIS-Connect API: `updateAlive`, `sendBedOccupancy`, `sendWardName`, `sendBedNo`, `mophIot`, `opdTimeService`, `sendNRefer` (ตาม `NREFER_AUTO_SEND` + ทุกกี่นาที), `sendISOnline` (ตาม `IS_AUTO_SEND`) พร้อมสถานะเปิด/ปิดใช้งาน
- **โหมด Linux:** หลังกรอก Host / IP / User / รหัสผ่าน (หรือ Private Key) กด **รีเฟรช** เพื่อดึงสถานะจากเครื่องปลายทางผ่าน SSH (`pm2 jlist` + `config` ในโฟลเดอร์ปลายทาง) จากนั้นจะรีเฟรชอัตโนมัติทุก 10 วินาที

> **หมายเหตุ:** ปุ่ม “ส่งทันที” (manual trigger) และการ์ด Token ส่วนกลาง ในภาพ HIS Connect Desktop v4 ต้องใช้ **HIS-Connect v4 API** — รุ่นที่ติดตั้งผ่าน Node v3 (superpck/his-connect) ยังไม่เปิด endpoint เหล่านี้ จึงแสดงเป็นตารางกำหนดการ + สถานะเปิด/ปิดใช้งานแทน

## เครื่องมือเสริม: HIS-Connect OPD Service Time Sender (v1.3.0)

Windows GUI (Rust + egui) แยกไฟล์ต่างหากจากตัวติดตั้ง (`HisConnectOpdSender.exe`) — สำหรับ **แสดงข้อมูลก่อนส่ง → แก้ SQL ที่ดึงข้อมูลได้ → กดส่งผ่าน API (POST)** ของงาน OPD Service Time (MOPH HIS Connect) รองรับ **HOSxP v3 และ v4** และเลือกฐานข้อมูลได้ **MySQL/MariaDB · PostgreSQL · SQL Server · Oracle**

- ดาวน์โหลด: https://github.com/mrit018/his-connect-installer-releases/releases/download/opd-sender-v1.3.0/HisConnectOpdSender.exe
- Release: https://github.com/mrit018/his-connect-installer-releases/releases/tag/opd-sender-v1.3.0
- Manifest อัปเดต: https://raw.githubusercontent.com/mrit018/his-connect-installer-releases/main/opd-sender-latest.json
- SHA-256: `5aa13be38d3c71db61e515734c1cf9fe820427f8e52ecd0e7cc8407158ad463a` · ขนาด 11,822,080 bytes
- **v1.3.0:** **ส่งทุกชุดจนครบรอบแรกก่อน แล้วส่งซ้ำเฉพาะชุดที่ล้มเหลว สูงสุด 3 รอบ (รอ 2 / 5 / 10 วินาที)** — ชุดที่สำเร็จไม่ถูกส่งซ้ำ · HTTP 500 ระดับแอป (เช่น `Failed to save OPD visit timestamp: insert into ...`) ไม่ retry ทันทีซ้ำ ๆ ในชุด แต่ไปส่งซ้ำในรอบถัดไปพร้อมชุดที่ล้มเหลวอื่น · ยังคง retry ทันที 4 ครั้งสำหรับ Cloudflare/gateway (502/503/504/520–526 รวม 525, 408/425/429) + 401 ขอ Token ใหม่ 1 ครั้ง · Log แสดง `ส่งครบรอบแรกแล้ว...`, `รอ X วินาที แล้วเริ่มส่งซ้ำรอบที่ n/3 (เฉพาะ N ชุดที่ล้มเหลว: ...)`, `(ส่งซ้ำรอบที่ n/3)`, `สรุปหลังส่งซ้ำ: สำเร็จ X/Y ชุด (รอบแรก A + ส่งซ้ำสำเร็จ B) · ยังล้มเหลว C ชุด` · UI แสดง `ส่งซ้ำสำเร็จ N ชุด` / `ส่งซ้ำทั้งหมด N รอบ`
- **v1.2.2:** แก้เคส `SQL ผิดพลาด (คำสั่งที่ 1): ERROR: character with byte sequence 0x90 in encoding "WIN874" has no equivalent in encoding "UTF8" | SQLSTATE 22P05` ที่เกิดกับ **SQL ที่ผู้ใช้แก้และบันทึกไว้** — `pg_ascii_safe_sql` แปลงอักษรพิเศษ/ภาษาไทยเป็น ASCII ครบทุกแบบ: `'...'`/`"..."`/`N'...'` → `U&'...'`/`U&"..."`, `E'...'` → `E'\uXXXX'`/`\UXXXXXXXX`, `$tag$...$tag$` → `U&'...'` (escape quote/backslash/Unicode), ลบ comment `--`/`/* */` · ลบ fallback `SET client_encoding + query` ใน simple-query เดียวกัน (ใช้ไม่ได้จริงเพราะ PostgreSQL แปลงทั้ง query เป็น UTF-8 ก่อนรัน SET) · ถ้ายังมีอักษร non-ASCII หลงเหลือนอกข้อความ/คอมเมนต์ จะแจ้ง error ชัดเจนพร้อมตำแหน่ง/รหัส U+xxxx แทน 22P05 · ทดสอบกับ PostgreSQL 13 session WIN874 กับ literal `'ไทย → € 😷'` ทุกแบบผ่านครบ
- **v1.2.1:** เปลี่ยน **ค่าเริ่มต้น Chunk size เป็น 10 รายการ/request** (เดิม 200) — ยังปรับเป็นค่าอื่นได้ 1–1000 ในช่อง `Chunk size` · state เดิมที่บันทึก `chunk_size = 200` (ค่าเริ่มต้นเก่า) จะถูกย้ายเป็น **10** อัตโนมัติเมื่อเปิดโปรแกรม (ค่าที่ผู้ใช้ตั้งเองอื่น ๆ เช่น 50/100 คงไว้) · ผู้ใช้ v1.2.0 อัปเดตอัตโนมัติเป็น v1.2.1 ผ่าน `opd-sender-latest.json`
- **v1.2.0:** **Auto Update ในตัวโปรแกรม** — เปิดโปรแกรมแล้วเช็ก `opd-sender-latest.json` จาก GitHub อัตโนมัติ ถ้ามีรุ่นใหม่จะดาวน์โหลด + ตรวจขนาด/SHA-256 + ใช้ PowerShell helper รอโปรแกรมปิดแล้วเขียนทับ `.exe` ที่รันอยู่ + เปิดเวอร์ชันใหม่ให้เอง (ถ้ากำลังดึง/ส่งข้อมูลจะรอจนเสร็จ · ตรวจสิทธิ์เขียนโฟลเดอร์ก่อนอัปเดต · มีแถบสถานะ `กำลังตรวจหาอัปเดต...` / `ใช้เวอร์ชันล่าสุดแล้ว` / `มีเวอร์ชันใหม่ vX — กำลังอัปเดตอัตโนมัติ` + ปุ่ม `ตรวจอีกครั้ง`/`อัปเดตเลย`/`ลองอีกครั้ง`) · **retry ชุดข้อมูลเมื่อเจอ HTTP 525 (Cloudflare) / 5xx ชั่วคราว** — status 408, 425, 429, 500, 502, 503, 504, 520–526 ลองใหม่สูงสุด 4 ครั้ง (backoff 0.8/1.6/3.2/6.4 วิ) + log บอกครั้งที่ลอง · ขอ Token retry status เดียวกันสูงสุด 4 ครั้ง · **ผู้ใช้ ≤ v1.1.6 ต้องโหลด v1.2.1 ไปวางเองหนึ่งครั้ง** (ผู้ใช้ v1.2.0 อัปเดตอัตโนมัติ) หลังจากนั้นจะอัปเดตอัตโนมัติ
- **v1.1.6:** แก้ `The requested function is not supported (os error -2146893054)` / `0x80090302` (Windows Schannel `SEC_E_UNSUPPORTED_FUNCTION`) ตอนขอ Token — เปลี่ยน TLS ของ HTTP จาก native-tls/Schannel เป็น **rustls + webpki-roots** ในตัวโปรแกรม (ไม่พึ่ง TLS ของ Windows) + ยังใช้ Proxy ของ Windows/env (`system-proxy`) · retry HTTP **502/503/504** ตอนขอ Token สูงสุด 3 ครั้ง (Cloudflare/gateway ล่มชั่วคราว) · hint รู้จัก Schannel HRESULT
- **v1.1.5:** เปิด `system-proxy` ของ reqwest — ใช้ **Proxy ของ Windows** และ env `HTTPS_PROXY`/`HTTP_PROXY`/`NO_PROXY` อัตโนมัติเหมือนเบราว์เซอร์ สำหรับเครื่อง รพ. ที่ต้องออกอินเทอร์เน็ตผ่าน Proxy (ก่อนหน้านี้ build แบบ `default-features=false` ไม่ได้เปิด system-proxy จึงต่อ `nrefer.moph.go.th` ตรง ๆ ไม่ได้ถ้าบังคับผ่าน Proxy) — ช่วยแก้เคส `error sending request for url (.../login/api-key)`
- **v1.1.4:** รายงาน error เครือข่ายตอนขอ Token / ส่งข้อมูลละเอียดขึ้น — แสดง kind + source chain จริงจาก OS/TLS/DNS (เช่น `connect — client error (Connect) → tcp connect error → No connection could be made... (os error 10061)`) แทน `error sending request for url (...)` เฉย ๆ + แนวทางแก้ตามสาเหตุ (DNS / TLS-ใบรับรอง / timeout-firewall / เครือข่าย) · ลองส่งซ้ำอัตโนมัติ 1 ครั้ง (เว้น 500ms) เมื่อเจอ transport error ชั่วคราว (ไม่ retry timeout/HTTP error)
- **v1.1.3:** จัดการอักษรพิเศษใน SQL/ข้อมูลสำหรับ MySQL และ PostgreSQL — **PostgreSQL** แปลง SQL เป็น ASCII-safe อัตโนมัติ (ลบ comment ที่มีภาษาไทย/สัญลักษณ์ + แปลง `'ข้อความไทย'` → `U&'\0E44...'`, `"ชื่อ"` → `U&"..."`) แก้ error `character with byte sequence 0x90 in encoding "WIN874" has no equivalent in encoding "UTF8"` · **MySQL** บังคับ `SET NAMES utf8mb4` (fallback `utf8`) รองรับไทย/อีโมจิ/อักษรพิเศษแม้ server default เป็น `tis620` · **ทุกเอนจิน** ตรวจ NUL (`0x00`) และอักขระควบคุม C0 ใน SQL ก่อนรัน (ปฏิเสธพร้อมบอกตำแหน่ง)
- **v1.1.2:** แก้ปัญหา PostgreSQL `ERROR: character with byte sequence ... in encoding "UTF8" has no equivalent in encoding "WIN874"` (SQLSTATE 22P05) — ตั้ง `SET client_encoding TO 'UTF8'` ทุกครั้งที่เชื่อมต่อ (best effort) และรับผลลัพธ์เป็น **base64 ของ UTF-8 JSON** (`encode(convert_to(row_to_json(__q)::text, 'UTF8'), 'base64')`) ซึ่งเป็น ASCII ล้วน จึงไม่ถูกแปลง encoding เป็น WIN874 ไม่ว่าฐานข้อมูล/พูลจะตั้งไว้อย่างไร (ทดสอบจำลอง session เป็น WIN874 บน PostgreSQL 13 แล้ว ทั้งข้อมูลไทย/€/→/•)
- **v1.1.1:** แก้ปัญหา PostgreSQL ขึ้น `SQL ผิดพลาด (คำสั่งที่ 1): db error` — เทมเพลต PostgreSQL ปรับวันที่/เวลาเป็นข้อความ (`LEFT(CAST(col AS TEXT), 10)` + `CAST(time AS TEXT)`) รองรับคอลัมน์ชนิด `date` / `timestamp` / `varchar` ทั้งหมด (ทดสอบจริงกับ PostgreSQL 13 แล้วทั้ง schema แบบ date/time และ varchar) · แสดง **ข้อความ error จริงจาก PostgreSQL** (severity / message / detail / hint / SQLSTATE / position) แทนคำว่า `db error` เฉย ๆ
- **v1.1.0:** รองรับ 4 ฐานข้อมูล เลือกได้ที่ช่อง **DB Client** — `MySQL / MariaDB (mysql, mysql2)` · `PostgreSQL (pg)` · `Microsoft SQL Server (mssql)` · `Oracle (oracledb)` (อ่าน `HIS_DB_CLIENT` จาก config + default port ตามเอนจิน: 3306/5432/1433/1521) · SQL เทมเพลตเริ่มต้นแยกตาม Provider × DB Client (8 ชุด) พร้อมไวยากรณ์วันที่/เวลาของแต่ละเอนจิน · ใช้ไดรเวอร์ในตัวโปรแกรมทั้งหมด (ไม่ต้องลง Oracle Client)
- **v1.0.2:** ปุ่มส่งข้อมูลตอบสนองชัดเจนขึ้น — ตรวจค่าก่อนส่ง (HOSPCODE / API Base URL / API Key / Secret Key) + แถบแดงแจ้งสาเหตุในช่อง 3, แถบเขียวเมื่อส่งสำเร็จ (`ส่งข้อมูลสำเร็จทั้งหมด X/Y ครั้ง · N รายการ`), แถบแดงพร้อมสาเหตุแรก + ข้อความจาก API เมื่อล้มเหลว, สถานะที่แถบหัว `กำลังส่งข้อมูล... (done/total ชุด)` ระหว่างส่ง, 401 แล้วขอ Token ใหม่ไม่สำเร็จจะรายงานเป็นผลของชุดนั้น
- **v1.0.1:** แก้ panic `mysql` crate (`Couldn't convert the value 'Null' to a desired type`) เมื่อเชื่อมต่อ DB แบบ loopback (`localhost`/`127.0.0.1`) บน Windows ที่ `@@socket` เป็น `NULL` — บังคับ `prefer_socket(false)` (TCP ล้วน) + ครอบ `catch_unwind` ให้แสดงเป็นข้อความ error แทนการ crash

### วิธีการทำงาน

1. **โหลดค่าจาก `config`** ของ HIS-Connect (ในคลิกเดียว — แก้ช่องใดก็ได้ภายหลัง)
2. **ตั้งวันที่ + แก้ SQL 3 ชุด** — ตัวแปร `{{hospcode}}`, `{{start_date}}`, `{{end_date}}` (หรือ `{{date}}`) ถูกแทนค่าก่อนรันจริง
3. **กด "ดึงข้อมูล (Preview)"** — รัน SQL กับฐานข้อมูล HIS ของ รพ. ตาม **DB Client** ที่เลือก (ยังไม่ส่งข้อมูลออก) แล้วรวมผลเป็น Payload: `visit` + `opd_visit_timestamp[]` + `diagnosis_opd[]` (จับคู่ด้วย `vn`/`visit_id`; แถว `stage_code='SERVICE'` ใช้เติม `time_finished` ให้ visit ที่ยังว่าง)
4. **ตรวจสอบข้อมูล** ในแท็บ ตาราง `opd_visit` / `opd_visit_timestamp` / `diagnosis_opd` / `JSON ที่จะส่ง` + อ่านคำเตือน `⚠` (แถวที่ `vn` ไม่ตรงจะไม่ถูกส่ง)
5. **กด "ส่งผ่าน API (POST)"** — ขอ Token `POST {NREFER_API_URL}/login/api-key` → ส่งเป็นชุด ๆ ละ `Chunk size` (ค่าเริ่มต้น 10, ปรับได้ 1–1000) ไป `POST {NREFER_API_URL}/service-time/save-service-time` (JSON array + gzip + Bearer token) · ถ้าเจอ `401` ขอ Token ใหม่แล้วลองซ้ำ 1 ครั้ง · ถ้าเจอ HTTP ชั่วคราว (408, 425, 429, 502, 503, 504, 520–526 เช่น **525 Cloudflare**) ลองใหม่ทันทีสูงสุด 4 ครั้ง (0.8/1.6/3.2/6.4 วิ) · **หลังส่งครบทุกชุดรอบแรก (v1.3.0):** ชุดที่ล้มเหลว (รวม HTTP 500 เช่น `Failed to save OPD visit timestamp`) จะถูก **ส่งซ้ำเฉพาะชุดนั้น สูงสุด 3 รอบ รอ 2/5/10 วินาที** — ชุดที่สำเร็จไม่ถูกส่งซ้ำ · ดูผลแต่ละชุดใน "ผลการส่งล่าสุด" และ Log
6. **อัปเดตอัตโนมัติ (v1.2.0+)** — ทุกครั้งที่เปิดโปรแกรมจะเช็ก `opd-sender-latest.json` (GitHub API contents, fallback raw.githubusercontent.com) ถ้ามีรุ่นใหม่จะดาวน์โหลด + ตรวจ SHA-256 + สลับไฟล์ `.exe` ที่รันอยู่ + เปิดเวอร์ชันใหม่ให้เอง (รอจนงานปัจจุบันเสร็จก่อน) · แสดงสถานะบนแถบหัวโปรแกรม

### รายละเอียดการตั้งค่า (ส่วนที่ 1 — การเชื่อมต่อ HIS DB & MOPH API)

| ช่อง / ปุ่ม | ความหมาย | ที่มาใน `config` / ค่าเริ่มต้น |
|---|---|---|
| **HIS Provider** | `HOSxP v3` หรือ `HOSxP v4` — ใช้เลือกเทมเพลต SQL (เก็บ SQL แยกกันต่อ Provider × DB Client = 8 ชุด) และส่งเป็น `hisProvider` ตอนขอ Token | `HIS_PROVIDER` |
| **HOSPCODE** | รหัสสถานพยาบาล ตัวเลข **5 หรือ 9 หลัก** (แทน `{{hospcode}}` และส่งตอนขอ Token) | `HOSPCODE` |
| **DB Client** | ชนิดฐานข้อมูล HIS: `MySQL / MariaDB (mysql, mysql2)` · `PostgreSQL (pg)` · `Microsoft SQL Server (mssql)` · `Oracle (oracledb)` — เปลี่ยนแล้วพอร์ตจะปรับเป็นค่าเริ่มต้นของเอนจินนั้น และ SQL แยกเก็บตาม Provider × DB Client (8 ชุด) | `HIS_DB_CLIENT` |
| **DB Host / Port / Name / User / Password** | การเชื่อมต่อฐานข้อมูล HIS — TCP ล้วน (MySQL ไม่ใช้ Unix socket) · Port เริ่มต้น: MySQL 3306 · PostgreSQL 5432 · SQL Server 1433 · Oracle 1521 · **Oracle: DB Name = Service Name** (fallback เป็น SID อัตโนมัติ) | `HIS_DB_HOST` / `HIS_DB_PORT` / `HIS_DB_NAME` / `HIS_DB_USER` / `HIS_DB_PASSWORD` |
| **Timeout (ms)** | เวลารอ HTTP ตอนขอ Token (1000–600000); ตอนส่งใช้ขั้นต่ำ 120 วินาที/ชุด | `MOPH_HTTP_TIMEOUT_MS` (ค่าเริ่มต้น 15000) |
| **API Base URL** | ปลายทาง MOPH nRefer API | `NREFER_API_URL` (ค่าเริ่มต้น `https://nrefer.moph.go.th/api/his`) |
| **API Key / Secret Key** | คีย์สำหรับขอ Token (ต้องเป็นค่าจริง) | `NREFER_APIKEY` หรือ `MOPH_ERP_APIKEY` / `NREFER_SECRETKEY` หรือ `MOPH_ERP_SECRETKEY` |
| **แสดงรหัส/คีย์** | ติ๊กเพื่อโชว์รหัสผ่าน/คีย์บนหน้าจอ (ปกติซ่อน) | — |
| **Chunk size** | จำนวน visit ต่อ 1 request (1–1000) — ปรับได้ตามต้องการ | ค่าเริ่มต้น `10` (state เดิมที่เป็น 200 จะถูกย้ายเป็น 10) |
| **Client IP (ถ้ามี)** | ค่า `ip` ที่ส่งตอนขอ Token — เว้นว่าง = ตรวจ LAN IP ของเครื่องอัตโนมัติ | — |
| **เลือกไฟล์ config...** | เลือกไฟล์ `config` แล้วเติมค่าทุกช่อง (จำ path ไว้โหลดครั้งถัดไป) | — |
| **บันทึกการตั้งค่า & SQL** | บันทึกการตั้งค่า (รวม DB Client) + SQL ทั้ง 3 ชุดของทุกคู่ Provider × DB Client ลง `state.json` (ไม่เก็บรหัสผ่าน/คีย์) | — |
| **ทดสอบเชื่อมต่อ DB** | เชื่อมต่อตาม DB Client ที่เลือกแล้วรัน query ทดสอบของเอนจินนั้น — MySQL: `VERSION(), NOW(), DATABASE()` · PostgreSQL: `version(), now(), current_database()` · SQL Server: `@@VERSION, GETDATE(), DB_NAME()` · Oracle: `'Oracle', SYSDATE, SYS_CONTEXT('USERENV','SERVICE_NAME') FROM dual` → แสดงผลใน Log | — |
| **ขอ Token** | ขอ Token ล่วงหน้า (ถ้าไม่กด จะขออัตโนมัติตอนส่ง) — แสดง `● มี Token แล้ว · ขอเมื่อ HH:MM:SS` | — |

### รายละเอียดการตั้งค่า (ส่วนที่ 2 — SQL ที่ใช้ดึงข้อมูล)

| ช่อง / ปุ่ม | ความหมาย |
|---|---|
| **วันที่เริ่ม / ถึง** | `YYYY-MM-DD` ใช้แทน `{{start_date}}` / `{{end_date}}` (ค่าเริ่มต้น = เมื่อวาน) · `{{date}}` = `{{start_date}}` |
| **แท็บ ชุดที่ 1: `opd_visit`** | ดึงรายการ visit หลัก (คอลัมน์ทั้งหมดจะกลายเป็นคีย์ใน JSON ของ visit) |
| **แท็บ ชุดที่ 2: `opd_visit_timestamp`** | ดึงเวลาแต่ละ stage — **ใส่หลายคำสั่งคั่นด้วย `;` ได้** (ค่าเริ่มต้น LAB + DRUG) ระบบรวมผลให้ |
| **แท็บ ชุดที่ 3: `diagnosis_opd`** | ดึงวินิจฉัย OPD — ต้องมีคอลัมน์ `vn` (หรือ `visit_id`) เพื่อจับคู่ |
| **ช่องแก้ SQL** | แก้ได้อิสระ เก็บแยกตาม **HIS Provider × DB Client** (เช่น `v3-mysql`, `v4-oracle`) · คอมเมนต์ `--`, `#`, `/* */`, `[...]`, `` `...` `` และ `;` ใน string ปลอดภัย |
| **คืนค่า SQL เริ่มต้น (ชุดนี้) / ทั้ง 3 ชุด** | คืนค่าเทมเพลตเริ่มต้นของ **HIS Provider × DB Client** ที่เลือกอยู่ (ตามไวยากรณ์ของเอนจินนั้น) |
| **ดึงข้อมูล (Preview)** | แทนค่าตัวแปร → รัน SQL ทั้ง 3 ชุด (connection เดียวกันตามลำดับ) → สร้าง Payload + แสดงตาราง/JSON |

### รายละเอียดการตั้งค่า (ส่วนที่ 3 — ข้อมูลก่อนส่ง & ส่งผ่าน API)

| รายการ | ความหมาย |
|---|---|
| **สรุปด้านบน** | `opd_visit N รายการ · opd_visit_timestamp M แถว · diagnosis_opd K แถว · payload X KB · ดึงเมื่อ HH:MM:SS` |
| **⚠ แจ้งเตือน** | จำนวนแถวของ timestamps/diagnosis ที่ `vn` ไม่ตรงกับ visit (จะไม่ถูกส่ง) + จำนวน visit ที่ถูกเติม `time_finished` จาก stage `SERVICE` |
| **แท็บตาราง 3 ชุด** | ดูข้อมูลจริงจาก SQL (แสดงสูงสุด 300 แถวแรก — ข้อมูลทั้งหมดยังถูกส่งครบ) |
| **แท็บ JSON ที่จะส่ง** | ตัวอย่าง JSON (pretty) 2 visit แรกจากทั้งหมด ตรงกับที่ส่งจริง |
| **ส่งผ่าน API (POST) — N รายการ** | ขอ Token (ถ้ามีอยู่แล้วใช้ต่อ) → แบ่งชุดตาม Chunk size → POST → แสดงผลต่อชุด |
| **ผลการส่งล่าสุด** | `สำเร็จ/ไม่สำเร็จ X/Y ครั้ง · N รายการ` + บรรทัดผลแต่ละชุด (HTTP status/ข้อผิดพลาด) |
| **Log (ด้านล่าง)** | บันทึกทุกขั้นตอนพร้อมเวลา `[HH:MM:SS]` (`[+]` สำเร็จ / `[!]` ผิดพลาด / `[i]` ข้อมูล) + ปุ่มล้าง Log |

### SQL เริ่มต้น (ตามสเปค Service Time)

| ชุด | คีย์ | คอลัมน์ปลายทาง |
|---|---|---|
| 1 | `opd_visit` | `visit_id, hospcode, vn, visit_date, prescription_no, triage_level, service_type, register_type, clinic_code, clinic_type, time_appointment, time_arrival, time_regis, time_finished, result_code, detail` |
| 2 | `opd_visit_timestamp` | `visit_id, vn, stage_code, reference_type, reference_code, clinic_code, clinic_type, time_start, time_end` |
| 3 | `diagnosis_opd` | `vn, diagtype, diagcode_type, diagcode` |

Payload ที่ส่ง = array ของ visit โดยแต่ละ visit มีคอลัมน์ทั้งหมดจากชุดที่ 1 + `opd_visit_timestamp` (array) + `diagnosis_opd` (array) — ทุก visit มีสองคีย์นี้เสมอ (array ว่าง `[]` ถ้าไม่มีข้อมูล)

**เทมเพลต SQL แยกตาม DB Client (2 provider × 4 เอนจิน = 8 ชุด)** — ปรับไวยากรณ์วันที่/เวลาให้อัตโนมัติ:

| ส่วน | MySQL / MariaDB | PostgreSQL | SQL Server | Oracle |
|---|---|---|---|---|
| `visit_id` | `CONCAT(hospcode,'-',vn)` | `CONCAT(...)` | `CONCAT(...)` | `'hospcode' \|\| '-' \|\| o.vn` |
| `visit_date` | `DATE_FORMAT(...)` | `LEFT(CAST(o.vstdate AS TEXT), 10)` | `CONVERT(varchar(10), ..., 23)` | `TO_CHAR(...)` |
| `time_regis / time_finished / time_start / time_end` | `TIMESTAMP(date, time)` | `LEFT(CAST(date AS TEXT), 10) \|\| ' ' \|\| CAST(time AS TEXT)` | `CONVERT(varchar(19), CAST(date AS datetime) + CAST(time AS datetime), 120)` | `TO_CHAR(date,'YYYY-MM-DD') \|\| ' ' \|\| TO_CHAR(time,'HH24:MI:SS')` |
| ช่วงวันที่ | `BETWEEN '{{start_date}}' AND '{{end_date}}'` | `LEFT(CAST(o.vstdate AS TEXT), 10) BETWEEN ...` | เหมือน MySQL | `TO_DATE(...)` + `< end + 1` |

> **PostgreSQL:** ใช้วันที่/เวลาแบบข้อความ (`LEFT(CAST(... AS TEXT), 10)`, `CAST(time AS TEXT)`) จึงรองรับคอลัมน์ `vstdate/vsttime/...` ทั้งชนิด `date`, `timestamp` และ `varchar` · ตั้ง `client_encoding=UTF8` + รับผลเป็น `encode(convert_to(row_to_json(__q)::text, 'UTF8'), 'base64')` (ASCII ล้วน — ไม่ติดปัญหา WIN874 / SQLSTATE 22P05) · **SQL ที่ส่งเป็น ASCII-safe (v1.1.3):** ลบ comment (`--`, `/* */`) และแปลง string literal / quoted identifier ที่มีอักษรพิเศษเป็น `U&'...'` / `U&"..."` จึงไม่เกิด error ขาเข้าแบบ WIN874→UTF8 · **MySQL:** `SET NAMES utf8mb4` (fallback `utf8`) รองรับไทย/อีโมจิ/อักษรพิเศษ · **ทุกเอนจิน:** ตรวจ NUL/อักขระควบคุมใน SQL ก่อนรัน · ถ้า SQL ผิดพลาดจะแสดงข้อความจริงจาก PostgreSQL เช่น `ERROR: relation "lab_master" does not exist | SQLSTATE 42P01 | position: ...` · **Oracle:** เทมเพลตสมมติว่าคอลัมน์วันที่/เวลาเป็น `DATE/TIMESTAMP` — ปรับให้ตรงกับ schema จริงของ รพ. ได้ในช่อง SQL · **SQL Server:** ใช้ `tiberius` + `trust_cert` · **Oracle:** ใช้ `oracle-rs` pure Rust (ไม่ต้องใช้ Oracle Client)

### API ที่เรียก

| ขั้นตอน | Method / URL | รายละเอียด |
|---|---|---|
| ขอ Token | `POST {NREFER_API_URL}/login/api-key` | body: `ip, apiKey, secretKey, hospcode, processPid, dateTime, sourceApiName="HIS-connect", apiVersion, subVersion, hisProvider` · header `Source-Agent` · อ่าน `token` จากคำตอบ |
| ส่งข้อมูล | `POST {NREFER_API_URL}/service-time/save-service-time` | body = gzip(JSON array ของ visits) · header `Authorization: Bearer <token>`, `Content-Encoding: gzip`, `Content-Type: application/json` · แบ่งชุดละ `Chunk size` (ค่าเริ่มต้น 10, ปรับได้ 1–1000) · HTTP 401 → ขอ Token ใหม่แล้วลองซ้ำ 1 ครั้ง |

- `NREFER_API_URL` ค่าเริ่มต้น: `https://nrefer.moph.go.th/api/his`
- `ip` ที่ส่งตอนขอ Token = `Client IP` ที่กรอก หรือ LAN IP ของเครื่อง (ตรวจอัตโนมัติ)
- บันทึก state: `%LOCALAPPDATA%\HisConnectOpdSender\state.json` — เก็บการตั้งค่า (รวม `db_client`) + SQL (คีย์ `<provider>-<db_client>` เช่น `v3-mysql`, `v4-oracle`) แต่ **ไม่เก็บ** รหัสผ่าน/API Key/Secret Key

### แก้ปัญหาเบื้องต้น

| อาการ | วิธีแก้ |
|---|---|
| `เชื่อมต่อฐานข้อมูลไม่สำเร็จ` | ตรวจ DB Client/Host/Port/User/Password, ไฟล์ `/etc/my.cnf` ฝั่ง MySQL ว่าเปิด TCP (`bind-address`/`skip-networking`), firewall พอร์ต (3306/5432/1433/1521) |
| PostgreSQL ขึ้น `SQL ผิดพลาด (คำสั่งที่ N): ERROR: ... \| detail: ... \| hint: ... \| SQLSTATE xxxxx` | ข้อความนี้เป็นข้อความจริงจาก PostgreSQL (ตั้งแต่ v1.1.1) — แก้ตามข้อความ เช่น `relation "lab_master" does not exist` → ตรวจ `search_path`/ชื่อตารางในแท็บชุดที่ 2 · `column ... does not exist` → แก้ชื่อคอลัมน์ใน SQL · ระบบ wrap SELECT เป็น base64 ของ `row_to_json` |
| PostgreSQL ขึ้น `character with byte sequence ... has no equivalent in encoding "WIN874"` (SQLSTATE 22P05) | แก้แล้วใน v1.1.2 — เดิมเซิร์ฟเวอร์/พูลตั้ง `client_encoding` เป็น WIN874 แต่ข้อมูลมีอักขระที่ WIN874 แปลงไม่ได้ (เช่น `→`) · v1.1.2 ตั้ง `client_encoding=UTF8` และรับผลเป็น base64 ASCII ล้วน |
| PostgreSQL ขึ้น `character with byte sequence 0x90 in encoding "WIN874" has no equivalent in encoding "UTF8"` (SQLSTATE 22P05) ตอนดึงข้อมูล แม้ใช้ v1.1.3+ | แก้ครบใน **v1.2.2** — เกิดจาก **SQL ที่ผู้ใช้แก้และบันทึกไว้** มีอักษรพิเศษ/ภาษาไทยใน `E'...'` / `N'...'` / `$tag$...$tag$` / `"ชื่อ"` หรือ comment ที่ยังหลุดการแปลง → v1.2.2 แปลงทุกอย่างเป็น ASCII-safe (`U&'...'`, `E'\uXXXX'`, ลบ comment) และถ้ามีอักษรพิเศษนอกข้อความ/คอมเมนต์จะแจ้ง error ชัดเจนพร้อมตำแหน่ง (`พบอักษรพิเศษ ... U+xxxx ...`) · วิธีง่ายสุด: กด **คืนค่า SQL เริ่มต้นทั้ง 3 ชุด** หรือแก้ SQL ตามข้อความ error |
| MySQL ข้อมูลไทย/อีโมจิกลายเป็น `?` หรือ error charset | v1.1.3 บังคับ `SET NAMES utf8mb4` (fallback `utf8`) ทุกครั้งที่เชื่อมต่อ — คอลัมน์/ตารางต้องเป็น `utf8mb4` ด้วยถ้าต้องการอีโมจิ |
| `SQL มีอักขระ NUL (0x00) ...` / `SQL มีอักขระควบคุมพิเศษ U+xxxx ...` | v1.1.3 ตรวจพบอักษรต้องห้ามใน SQL (ทุก DB) — ลบอักขระตามตำแหน่งที่แจ้งออกจากช่อง SQL |
| SQL Server เชื่อมต่อไม่ได้ / login failed | ตรวจพอร์ต 1433, เปิด TCP/IP + SQL Authentication, ผู้ใช้/รหัสผ่าน (`trust_cert` ให้อัตโนมัติ) |
| Oracle `เชื่อมต่อ Oracle ไม่สำเร็จ — Service Name / SID` | ตรวจ Host/Port 1521, `DB Name` = Service Name หรือ SID, ผู้ใช้/รหัสผ่าน, listener |
| panic `mysql` เรื่อง `Null` / `convert` | ใช้ v1.0.1 (บังคับ `prefer_socket(false)` + catch_unwind) |
| `Unknown column ...` (เช่น `lab_master`, `opitemrece.rece_time/disp_time`) | ชื่อตาราง/ฟิลด์โมดูล Lab/ห้องยาต่างจากตัวอย่าง — แก้ SQL ในแท็บชุดที่ 2 หรือลบคำสั่ง stage นั้น |
| `HOSPCODE ต้องเป็นตัวเลข 5 หรือ 9 หลัก` / วันที่ผิดรูปแบบ | แก้ HOSPCODE / วันที่ (`YYYY-MM-DD`, เริ่มไม่หลังสิ้นสุด) |
| `ไม่พบข้อมูลจากชุดที่ 1` | ไม่มีข้อมูลในช่วงวันที่ — เปลี่ยนวันที่หรือแก้ WHERE |
| `ต้องมีคอลัมน์ vn หรือ visit_id` | เติม `o.vn AS vn` ใน SELECT ของชุดที่ 1 (หรือใช้ `visit_id`) |
| `⚠ ... ไม่ตรง vn` | WHERE/ช่วงวันที่ของ 3 ชุดไม่ตรงกัน หรือคอลัมน์ `vn` ในชุดที่ 2/3 ไม่ตรงรูปแบบ |
| `ขอ Token ไม่สำเร็จ (HTTP 401/403)` | ตรวจ API Key/Secret Key/HOSPCODE/Client IP กับ MOPH |
| `The requested function is not supported (os error -2146893054)` / `0x80090302` / `SEC_E_UNSUPPORTED_FUNCTION` ตอนขอ Token | v1.1.6 เปลี่ยน HTTP TLS เป็น rustls + webpki-roots ในตัวโปรแกรมแล้ว (ไม่ใช้ Windows Schannel อีก) — ถ้ายังพบให้ตรวจวันเวลาเครื่อง/Proxy ที่ดัก SSL |
| `ขอ Token ไม่สำเร็จ (HTTP 502/503/504): error code: 502` | ปลายทาง MOPH/Cloudflare ล่มชั่วคราว — v1.1.6 ลองใหม่ให้สูงสุด 3 ครั้ง (เว้น 300ms/600ms) แล้วยังแสดง HTTP status/body ถ้ายังล้มเหลว; ลองใหม่ภายหลังหรือตรวจสถานะ API |
| ส่งได้บางชุด แล้วขึ้น `HTTP 500 — {"status":500,"message":"Failed to save OPD visit timestamp: insert into ..."}` | **HTTP 500 = ฝั่ง MOPH/ฐานข้อมูลปลายทางบันทึกไม่สำเร็จ** (มักเป็นปัญหาข้อมูล/สคีมาฝั่งเซิร์ฟเวอร์) · **v1.3.0** ส่งทุกชุดจนครบก่อน แล้ว **ส่งซ้ำเฉพาะชุดที่ล้มเหลวสูงสุด 3 รอบ (รอ 2/5/10 วิ)** — ชุดที่สำเร็จไม่ถูกส่งซ้ำ · ถ้าครบ 3 รอบแล้วยัง 500 ให้ตรวจข้อความ `message` จาก MOPH (ข้อมูลในชุดนั้นอาจทำให้ insert ฝั่ง MOPH พัง เช่น timestamp/visit_id ซ้ำหรือผิดรูปแบบ) |
| `เชื่อมต่อ API ขอ Token ไม่สำเร็จ (...): connect — ...` / `error sending request for url (...)` | v1.1.5 ใช้ Proxy ของ Windows/env (`HTTPS_PROXY`/`NO_PROXY`) อัตโนมัติแล้ว — ถ้ายังไม่ได้ ดู source chain จริงต่อท้าย (v1.1.4): `dns`/`lookup` → แก้ DNS ของเครื่อง · `certificate`/`tls`/`handshake` → ตรวจวันเวลา/Proxy ดัก SSL/อัปเดต TLS Windows · `timed out` → firewall/เพิ่ม Timeout · `refused`/`reset`/`unreachable` → ตรวจอินเทอร์เน็ต/firewall/Proxy (ต้องเปิด outbound HTTPS TCP 443 ไป `nrefer.moph.go.th`) · ลองเปิด URL เดียวกันในเบราว์เซอร์/`curl` บนเครื่องนั้น · ระบบลองซ้ำอัตโนมัติ 1 ครั้ง |
| ส่งแล้ว timeout | ลด `Chunk size` (เช่น 50–100) หรือเพิ่ม `Timeout (ms)` |

> **หมายเหตุ:** ชื่อตาราง/คอลัมน์โมดูล Lab (`lab_master`) และห้องยา (`opitemrece.rece_time` / `disp_time`) ในเทมเพลตชุดที่ 2 เป็นตัวอย่างตามเอกสาร — ควรยืนยันกับฐานข้อมูลจริงของแต่ละ รพ. และแก้ SQL ได้ในโปรแกรม · `result_code` map จาก `ovst.ovstost` (`A→1, I→2, R→3, อื่น ๆ→9`) ควรตรวจกับรหัสจริงของ รพ. · แนะนำใช้ผู้ใช้ฐานข้อมูลแบบอ่านอย่างเดียวสำหรับโปรแกรมนี้

## ไฟล์ใน repo นี้

| ไฟล์ | หน้าที่ |
|---|---|
| `index.html` | หน้าเว็บแนะนำ + คู่มือการติดตั้ง + ปุ่มดาวน์โหลด (GitHub Pages) |
| `latest.json` | ข้อมูลเวอร์ชันล่าสุดสำหรับ auto-update ของ **HisConnectInstaller.exe** (`version`, `download_url`, `sha256`, `size`, `notes`, `published_at`) |
| `opd-sender-latest.json` | ข้อมูลเวอร์ชันล่าสุดสำหรับ auto-update ของ **HisConnectOpdSender.exe** (v1.2.0+) — คนละไฟล์กับ installer |
| `screenshot.png`, `screenshot-linux.png`, `screenshot-windows.png` | ภาพหน้าจอโปรแกรม v1.3.0 (โหมด Windows / Linux — มีแถบแดชบอร์ดบริการด้านบน) |
| `favicon.ico`, `icon-256.png` | โลโก้/ไอคอนใหม่มอนอแกรม **HC** (ico หลายขนาด 16–256px + PNG 256px) |
| GitHub Releases (tag `vX.Y.Z`) | ไฟล์ `HisConnectInstaller.exe` และ `latest.json` ของเวอร์ชันนั้น |

## ระบบอัปเดตอัตโนมัติ

ตัวโปรแกรมจะอ่าน `latest.json` (ช่องทางหลัก: GitHub API contents, fallback: raw.githubusercontent.com)
ทุกครั้งที่เปิดใช้งาน ถ้าพบเวอร์ชันใหม่กว่าจะ**อัปเดตอัตโนมัติทันทีโดยไม่ต้องกดปุ่ม** — แสดงข้อความ
**“มีเวอร์ชันใหม่ vX.Y.Z — ระบบจะอัปเดตอัตโนมัติ”** บนแถบด้านบน แล้วดาวน์โหลด `.exe` จาก `download_url`
ตรวจขนาด + SHA-256 + สลับไฟล์และเปิดเวอร์ชันใหม่ให้อัตโนมัติ (ถ้ากำลังทำงานอยู่จะรอจนเสร็จก่อน)

### ขั้นตอนปล่อยเวอร์ชันใหม่ (สำหรับผู้ดูแล)

1. แก้ `version` ใน `Cargo.toml` ของ private source repo แล้ว `cargo build --release`
2. สร้าง GitHub Release tag `vX.Y.Z` และอัปโหลด `HisConnectInstaller.exe` (+ `latest.json`)
3. อัปเดต `latest.json` บน branch `main` (`version`, `download_url`, `sha256`, `size`, `notes`, `published_at`)
4. อัปเดต `index.html` ถ้ามีฟีเจอร์ใหม่ (เว็บโหลดเวอร์ชัน/ขนาด/SHA-256 จาก `latest.json` อัตโนมัติอยู่แล้ว)

> ตรวจ SHA-256 ของไฟล์ที่ปล่อย:
> `Get-FileHash .\HisConnectInstaller.exe -Algorithm SHA256`
