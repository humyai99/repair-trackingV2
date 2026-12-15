================================================================================
เอกสารส่งมอบและรายละเอียดทางเทคนิค (MIS / IT Handover Document)
ระบบ Maintenance & Repair Cloud Dashboard (ระบบติดตามและแจ้งซ่อม)
บริษัท สี่พระยาก่อสร้าง จำกัด
================================================================================

1. ภาพรวมของระบบ (System Overview)
--------------------------------------------------------------------------------
- ชื่อระบบ: Maintenance & Repair Cloud Dashboard
- ลักษณะระบบ: Single-Page Web Application (SPA) / Client-side Architecture
- ประเภทไฟล์: HTML5 / CSS3 / Vanilla JavaScript (ES Modules)
- การทำงาน: เป็นเว็บแบบ Static Web ทำงานบนฝั่งเบราว์เซอร์โดยตรง ไม่ต้องผ่านขั้นตอน Build/Compile สามารถเปิดใช้งานผ่าน Web Browser ทันที หรือนำขึ้น Web Server ใดๆ ก็ได้

2. โครงสร้างไฟล์ในชุด Source Code (File Structure)
--------------------------------------------------------------------------------
1) index.html
   - ไฟล์หน้าเว็บหลักและ Source Code ทั้งหมดของระบบ (HTML โครงสร้าง, CSS สไตล์ UI, และ JavaScript การทำงาน)
   - ขนาดไฟล์: ประมาณ 380 KB (ครบถ้วนทุกบรรทัด โค้ดตัวเต็ม 6,900+ บรรทัด)
2) logo_siphraya.png
   - ไฟล์ภาพโลโก้ของบริษัทที่ใช้แสดงผลบน Header และในรายงาน/ใบแจ้งซ่อม
3) README.txt
   - เอกสารแนะนำการติดตั้งและรายละเอียดทางเทคนิคฉบับนี้

3. สถาปัตยกรรมและเทคโนโลยีที่ใช้ (Tech Stack & Architecture)
--------------------------------------------------------------------------------
- Frontend UI / Core:
  * HTML5, CSS3 (Modern Glassmorphism Design, Responsive)
  * JavaScript ES6+ (Native Modules)
- Backend & Cloud Services:
  * Google Firebase:
    - Firebase Authentication: ระบบยืนยันตัวตนและการเข้าสู่ระบบ (Session Persistence)
    - Cloud Firestore: ฐานข้อมูล NoSQL แบบ Realtime
    - Collections หลักที่ใช้งาน:
      1. `repair_jobs` (ข้อมูลงานแจ้งซ่อมและประวัติการซ่อม)
      2. `authorized_users` (ข้อมูลผู้ใช้งานและสิทธิ์ในระบบ)
      3. `backup_logs` (ประวัติการสำรองข้อมูล)
- Third-party Libraries (เรียกผ่าน CDN ไม่ต้องติดตั้งในเครื่อง):
  * Chart.js (CDN: cdn.jsdelivr.net) - แสดงกราฟสถิติงานซ่อม
  * xlsx-js-style (CDN: cdn.jsdelivr.net) - จัดการ Export รายงานเป็น Excel
  * PDF.js (CDN: cdnjs.cloudflare.com) - ประมวลผลและอ่านเอกสาร PDF
  * Google Fonts (CDN: fonts.googleapis.com) - ฟอนต์ Anuphan, Outfit, Sarabun

4. ข้อกำหนดและการเปิดใช้งาน (Deployment & Requirements)
--------------------------------------------------------------------------------
- ความต้องการของระบบ:
  * คอมพิวเตอร์หรืออุปกรณ์ที่เชื่อมต่ออินเทอร์เน็ตได้ (เพื่อเชื่อมต่อ Firebase และโหลด CDN Libraries)
  * เว็บบราวเซอร์เวอร์ชันใหม่ เช่น Google Chrome, Microsoft Edge, Firefox, Safari
- การเปิดใช้งาน (ทดสอบในเครื่อง):
  * ดับเบิลคลิกเปิดไฟล์ index.html ด้วย Web Browser ได้ทันที หรือ
  * รันผ่าน Local Web Server เช่น Live Server, Python http.server (python -m http.server 8080), หรือ Node.js serve
- การนำขึ้น Production / Hosting:
  * สามารถนำไฟล์ทั้งหมด (index.html, logo_siphraya.png) ไปวางใน Document Root ของ Web Server ได้ทันที เช่น:
    - IIS (Internet Information Services)
    - Nginx / Apache HTTP Server
    - Cloud Hosting (Firebase Hosting, Cloudflare Pages, AWS S3 / CloudFront, ฯลฯ)
  * ไม่ต้องมี Node.js runtime หรือ PHP/Java บน Server เพราะเป็นการประมวลผลฝั่ง Client 100%

5. หมายเหตุและข้อแนะนำสำหรับแผนก MIS / IT
--------------------------------------------------------------------------------
- การจัดการสิทธิ์และความปลอดภัย Firebase:
  * โครงการนี้ผูกกับ Firebase Project: machine-repair-tracking-4697b
  * หากต้องการย้ายฐานข้อมูลหรือเปลี่ยนสิทธิ์เป็นขององค์กร สามารถแก้ไขการตั้งค่าใน firebaseConfig (ค้นหาคำว่า firebaseConfig ในไฟล์ index.html)
- ไม่มีการเก็บรหัสผ่านหรือความลับที่เป็นอันตรายในโค้ด (Firebase API Key ใน Client Web เป็นค่า Public Identifier ตามมาตรฐานของ Google Firebase ส่วนความปลอดภัยถูกควบคุมผ่าน Firestore Security Rules)

================================================================================
จัดเตรียมโดย: แผนกซ่อมบำรุงจักรกลล้อเลื่อนและซ่อมแซมเครื่องจักร
================================================================================