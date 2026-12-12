<div align="center">

<h1>📊 Production Step Report Dashboard &amp; Automation (Step 1–5)</h1>

<p>
  <strong>
    Zero-Dependency Offline HTML Dashboard สำหรับสรุปประสิทธิภาพการผลิต Step 1–5 โรงงานบางคล้า,<br />
    อ่านตรงจากไฟล์ Excel ขนาดใหญ่แบบ Streaming, เรนเดอร์รายงานภาพความละเอียดสูงครบ 4 ชุด,<br />
    เก็บฐานประวัติ History ในเครื่อง และส่งเข้า LINE Group อัตโนมัติในคลิกเดียว
  </strong>
</p>

<p>
  <img src="https://img.shields.io/badge/ZERO--DEPENDENCY-SINGLE%20HTML-0E6B47?style=for-the-badge" alt="Zero-Dependency Single HTML" />
  <img src="https://img.shields.io/badge/OFFLINE--FIRST-BROWSER%20ENGINE-1A2420?style=for-the-badge" alt="Offline-First Browser Engine" />
  <img src="https://img.shields.io/badge/PLANT-BANGKLA-1E5A8A?style=for-the-badge" alt="Plant Bangkla" />
  <br />
  <img src="https://img.shields.io/badge/STREAMING%20XLSX-LARGE%20FILE%20SAFE-2E8B57?style=for-the-badge" alt="Streaming XLSX" />
</p>

<p>
  <img src="https://img.shields.io/badge/LINE-AUTO--SEND%20%2B%20CAROUSEL-06C755?style=for-the-badge&logo=line&logoColor=white" alt="LINE Auto-Send" />
  <img src="https://img.shields.io/badge/PLATFORM-MACOS%20%26%20WINDOWS-C5A059?style=for-the-badge" alt="macOS and Windows" />
</p>

<p>
  <a href="#-จุดเด่นของโปรเจกต์-key-highlights">จุดเด่น</a> •
  <a href="#-รายงานทั้ง-4-ชุด-step-1-2-3-5">รายงานทั้ง 4 ชุด</a> •
  <a href="#-ตัวอย่างการใช้งาน">ตัวอย่างหน้าจอ</a> •
  <a href="#-วิธีเริ่มใช้งาน-quick-start">วิธีใช้งาน</a> •
  <a href="./MANUAL.md">📘 คู่มือฉบับเต็ม (MANUAL)</a> •
  <a href="#-ความปลอดภัยและความเป็นส่วนตัว">ความปลอดภัย</a>
</p>

</div>

---

## ✨ จุดเด่นของโปรเจกต์ (Key Highlights)

- **⚡ Zero-Dependency & Offline-First:** ไฟล์เดี่ยว `step report.html` เปิดด้วย Chrome/Edge ได้ทันที ไม่ต้องลงโปรแกรม ไม่ต้องใช้เซิร์ฟเวอร์ ข้อมูลการผลิตไม่ออกนอกเครื่อง
- **🚀 Streaming XLSX Parser:** อ่านไฟล์ Excel ขนาดใหญ่ (`data alldoc` + `Export (80,81)`) แบบสตรีมมิ่งทีละแถว ไม่ทำให้เบราว์เซอร์ค้าง พร้อมแอนิเมชันหมูวิ่งแสดงความคืบหน้าและกด `ESC` ยกเลิกได้
- **📅 นับครบ 7 วันผลิตอัตโนมัติ (ข้ามวันพระ/วันหยุด):** แสดงกราฟย้อนหลังครบ 7 วันที่มีการผลิตจริงเสมอ แม้มีวันพระคั่นกลาง
- **🔧 ปรับแก้ตัวเลขหน้างานได้ทันที:**
  - **Step-1:** ปรับ นน.ตัน (`ซีก / หัว / เครื่องใน / อื่นๆ`) ให้ตรงระบบ OMS พร้อมคำนวณ Yield อัปเดตทั้งการ์ด KPI และกราฟทันที
  - **Step-5:** เลือกวันที่จาก Dropdown (ค่าเริ่มต้น = วันล่าสุด) เพื่อปรับจำนวนหม้อต้มพร้อมปุ่มคืนค่าอัตโนมัติ
- **💾 ฐานประวัติ (History) ในเครื่อง:** บันทึกข้อมูลสรุปลง `localStorage` เปิดดูซ้ำได้ทันทีไม่ต้องรออ่านไฟล์ใหญ่ซ้ำ รองรับรวมประวัติอัตโนมัติ และ Export / Import `.json`
- **💬 ส่งเข้า LINE อัตโนมัติ & Export ครบวงจร:** รองรับ `📋 Copy รูป` แปะ LINE ทันที, `Export PNG / JPG`, `Export ทั้งหมด (ZIP)`, Dropdown เลือกเฉพาะรูปที่ต้องการส่ง และส่งตรงผ่าน **Google Apps Script LINE Relay** (ใช้ร่วมกับ Dispatch v4 ได้ทันที)

---

## 📈 รายงานทั้ง 4 ชุด (Step 1, 2, 3, 5)

| ลำดับ | รายงาน | รายละเอียดหลักที่แสดงผล |
| :---: | :--- | :--- |
| **1** | **ประสิทธิภาพการผลิต Step-1** | • **3 การ์ด KPI:** หมูเป็นเข้าเชือด (นน.ตัน / ตัว / เฉลี่ย), ผลได้แยกชิ้นส่วน (ซีก / หัว / เครื่องใน / อื่นๆ), Yield รวม<br />• **5 กราฟ Executive:** หมูเข้าเทียบ นน.เฉลี่ย, Yield Step-1 พร้อม Target, รับเข้าเทียบ CAP 2,800 ตัว/วัน, Yield แยกสายพันธุ์, นน.เฉลี่ยแยกสายพันธุ์ |
| **2** | **ประสิทธิภาพการผลิต Step-2** | • **3 การ์ด KPI ค่าเฉลี่ยต่อวัน:** ตัดแต่งผลิต, ผลได้ & `% Yield`, หมูซีกขายตลาด<br />• **3 กราฟ:** ปริมาณตัดแต่งผลิต (ตัว), น้ำหนักผลได้พร้อมเส้น `% Yield Step-2` และเส้นประค่าเฉลี่ย 7 วัน, จำนวนหมูซีกขายตลาดพร้อมเส้นประค่าเฉลี่ย |
| **3** | **ประสิทธิภาพการผลิต Step-3** | • **3 การ์ด KPI ค่าเฉลี่ยต่อวัน:** เบิกสุทธิเฉลี่ย, ผลได้เฉลี่ย, `% Yield` เฉลี่ย<br />• **ตาราง 2 การ์ดลอยซ้าย–ขวา:** 9 สถานีตัดแต่งพิเศษ (`SL01`–`SL09`) แยก เบิก / ผลได้ รายวัน + แถบรวม<br />• **กราฟ `% Yield Step-3`:** พร้อมเส้นประค่าเฉลี่ยโทนเทาโปร่งใส |
| **4** | **ประสิทธิภาพการผลิต Step-5** | • **4 การ์ด KPI:** ยอดผลิตสะสม, เฉลี่ยผลิต/วัน, `%Utilize` เฉลี่ย, จำนวนหม้อต้มเฉลี่ย<br />• **กราฟแท่งซ้อน + เส้น `%Utilize`:** แยกเลือดหมูก้อนปรุงรส (ธรรมดา / สิงคโปร์) พร้อมเส้นประค่าเฉลี่ยทั้ง 2 แกน (จำนวนถาดด้านซ้าย & `%Utilize` ด้านขวา)<br />• **ตาราง 2 การ์ดลอยซ้าย–ขวา:** แยกรายการสรุปกับตัวเลขรายวันชัดเจนเข้าชุดกับ Step-3 |

---

## 🖼️ ตัวอย่างการใช้งาน

> 📖 ดูคำอธิบายแบบละเอียดทีละปุ่มพร้อม Checklist และ FAQ ได้ที่ **[MANUAL.md](./MANUAL.md)**

<details open>
  <summary><strong>1. แถบคำสั่งด้านบน & การส่งเข้า LINE</strong></summary>
  <br />
  <img src="./docs/images/guide-1-topbar.png" alt="Topbar & LINE Controls" width="100%" />
</details>

<details>
  <summary><strong>2. กล่องอัปโหลดไฟล์ Excel & ฐานประวัติ (History)</strong></summary>
  <br />
  <img src="./docs/images/guide-2-upload-history.png" alt="Upload & History Panel" width="100%" />
</details>

<details>
  <summary><strong>3. แถบควบคุมวันที่ / CAP / Target & Dropdown เลือกรูปส่ง</strong></summary>
  <br />
  <img src="./docs/images/guide-3-controls-tabs.png" alt="Controls & Report Selector" width="100%" />
</details>

<details>
  <summary><strong>4. แถบปรับแก้ค่า Step-1 (เทียบ OMS) & Step-5 (จำนวนหม้อต้ม)</strong></summary>
  <br />
  <img src="./docs/images/guide-4-editors-cards.png" alt="Step-1 & Step-5 Editors" width="100%" />
</details>

---

## 🚀 วิธีเริ่มใช้งาน (Quick Start)

1. ดาวน์โหลดไฟล์ **[`step report.html`](./step%20report.html)** มาไว้ในเครื่อง
2. ดับเบิลคลิกเปิดด้วย **Google Chrome** หรือ **Microsoft Edge**
3. ลากไฟล์ **`ผลิตบางคล้า.xlsx`** (ที่มีชีต `data alldoc` และ `Export (80,81)`) ลงในกรอบอัปโหลด
4. ตรวจสอบรายงานทั้ง 4 ชุด (หากต้องการปรับ นน.ตัน Step-1 เทียบ OMS หรือจำนวนหม้อต้ม Step-5 สามารถแก้ได้ที่แถบด้านบนการ์ด)
5. กด **`ส่งเข้า LINE`** เพื่อส่งอัตโนมัติ หรือกด **`📋 Copy รูป`** / **`Export ZIP`**

---

## 📁 โครงสร้างโปรเจกต์

```text
.
├── step report.html              # เว็บแอปหลักแบบไฟล์เดี่ยว (Zero-Dependency)
├── README.md                     # หน้าแรกของ Repository
├── MANUAL.md                     # คู่มือการใช้งานฉบับละเอียดพร้อมลูกศรชี้
├── .gitignore                    # ป้องกันไฟล์ Excel / ข้อมูลบริษัท / ไฟล์ภายในไม่ให้ขึ้น Git
└── docs/
    └── images/                   # ภาพประกอบคู่มือ (สร้างจากข้อมูลจำลอง 100%)
        ├── guide-1-topbar.png
        ├── guide-2-upload-history.png
        ├── guide-3-controls-tabs.png
        └── guide-4-editors-cards.png
```

---

## 🔒 ความปลอดภัยและความเป็นส่วนตัว

- **ไม่มีข้อมูลบริษัทใน Repository:** `.gitignore` บล็อกไฟล์ข้อมูลจริงทั้งหมด (`*.xlsx`, `*.xls`, `*.csv`, `*.json`, `*.zip` และโฟลเดอร์ข้อมูลต้นทาง)
- **ไม่มี Secret / URL ฝังในโค้ด:** ค่าตั้งค่า LINE Relay URL, Shared Secret และรหัสห้อง LINE เก็บไว้เฉพาะใน `localStorage` ของเบราว์เซอร์ผู้ใช้งานเท่านั้น
- **ภาพประกอบใช้ Mock Data 100%:** ตัวเลขและชื่อไฟล์ในภาพตัวอย่างทั้งหมดเป็นข้อมูลจำลองเพื่อการอธิบายการใช้งาน
