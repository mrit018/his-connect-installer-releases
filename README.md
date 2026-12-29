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

## เครื่องมือเสริม: HIS-Connect OPD Service Time Sender (v1.0.1)

Windows GUI (Rust + egui) แยกไฟล์ต่างหากจากตัวติดตั้ง (`HisConnectOpdSender.exe`) — สำหรับ **แสดงข้อมูลก่อนส่ง → แก้ SQL ที่ดึงข้อมูลได้ → กดส่งผ่าน API (POST)** ของงาน OPD Service Time (MOPH HIS Connect) รองรับ **HOSxP v3 และ v4**

- ดาวน์โหลด: https://github.com/mrit018/his-connect-installer-releases/releases/download/opd-sender-v1.0.1/HisConnectOpdSender.exe
- Release: https://github.com/mrit018/his-connect-installer-releases/releases/tag/opd-sender-v1.0.1
- SHA-256: `03017593ad209350ff5f81ebc3f3e5eb1323e9c8f22ecbd5b3fb86b46e5235e4` · ขนาด 7,821,824 bytes
- **v1.0.1:** แก้ panic `mysql` crate (`Couldn't convert the value 'Null' to a desired type`) เมื่อเชื่อมต่อ DB แบบ loopback (`localhost`/`127.0.0.1`) บน Windows ที่ `@@socket` เป็น `NULL` — บังคับ `prefer_socket(false)` (TCP ล้วน) + ครอบ `catch_unwind` ให้แสดงเป็นข้อความ error แทนการ crash
- โหลดการตั้งค่าจาก `config` ของ HIS-Connect: `HOSPCODE`, `HIS_PROVIDER`, `HIS_DB_*`, `NREFER_API_URL`, API Key/Secret
- SQL เริ่มต้น 3 ชุดตามสเปค: `opd_visit`, `opd_visit_timestamp` (หลายคำสั่งคั่นด้วย `;`), `diagnosis_opd` — แก้ไข/คืนค่าเริ่มต้นได้ แยกเก็บต่อ provider + ตัวแปร `{{hospcode}}`, `{{start_date}}`, `{{end_date}}` (หรือ `{{date}}`)
- Preview ตารางทั้ง 3 ชุด + ตัวอย่าง JSON ที่จะส่งจริง (จับคู่ด้วย `vn`, เติม `time_finished` จาก stage `SERVICE`)
- ส่งจริง: `POST {NREFER_API_URL}/login/api-key` → `POST {NREFER_API_URL}/service-time/save-service-time` (JSON array + gzip + Bearer token, แบ่งชุดละ 200 รายการ ปรับได้, retry 401 อัตโนมัติ)
- บันทึกการตั้งค่า + SQL ที่แก้ไว้ที่ `%LOCALAPPDATA%\HisConnectOpdSender\state.json` (ไม่บันทึกรหัสผ่าน/API key)

> **หมายเหตุ:** ชื่อตาราง/คอลัมน์โมดูล Lab (`lab_master`) และห้องยา (`opitemrece.rece_time` / `disp_time`) ในเทมเพลตชุดที่ 2 เป็นตัวอย่างตามเอกสาร — ควรยืนยันกับฐานข้อมูลจริงของแต่ละ รพ. และแก้ SQL ได้ในโปรแกรม

## ไฟล์ใน repo นี้

| ไฟล์ | หน้าที่ |
|---|---|
| `index.html` | หน้าเว็บแนะนำ + คู่มือการติดตั้ง + ปุ่มดาวน์โหลด (GitHub Pages) |
| `latest.json` | ข้อมูลเวอร์ชันล่าสุดสำหรับ auto-update (`version`, `download_url`, `sha256`, `size`, `notes`, `published_at`) |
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
