# WordPress Custom HTML blocks — RU Kanchanaburi Design System

บล็อกในโฟลเดอร์นี้เขียนตาม **RU Kanchanaburi Design System** (Claude Design handoff bundle)
คัดลอกไปวางใน WordPress Custom HTML Block ได้ทันที ไม่ต้องแก้ธีมหรือโหลด CSS เพิ่ม

| ไฟล์ | slug | หน้า |
|---|---|---|
| `how-to-apply-for-graduation.html` | `how-to-apply-for-graduation` | วิธีการแจ้งจบการศึกษา |

## หลักการที่ใช้

**Token** — ค่าสี ตัวอักษร ระยะห่าง มุม เงา และ motion คัดลอกตรงจาก `tokens/colors.css`,
`tokens/typography.css`, `tokens/spacing.css`, `tokens/elevation.css` ของ design system
โดยประกาศไว้ใน scope `.rukan-block` เท่านั้น ไม่รั่วออกไปชนกับธีม WordPress
เมื่อใดที่หน้าเว็บโหลด `styles.css` ของ design system แล้ว ให้ลบบล็อก token ในไฟล์ทิ้งได้ทันที
เพราะชื่อตัวแปรตรงกันทุกตัว

**สี** — navy `#030AC0` ถือโครงสร้างทั้งหมด (หัวข้อ ปุ่มหลัก แถบท้ายหน้า)
gold `#F2A900` ใช้อย่างจำกัดเฉพาะเส้น 3px, eyebrow และ focus ring
สี semantic ปรากฏเฉพาะในแถบ tinted-50 + ข้อความน้ำหนัก 600 + เส้นขอบสีเดียวกัน

**ตัวอักษร** — Kanit สำหรับหัวข้อ ปุ่ม ป้าย eyebrow · Sarabun สำหรับเนื้อความ
สเกล 12·14·16·18·20·24·30·36·44 line-height เนื้อความ 1.75 หัวข้อ 1.3

**เลย์เอาต์** — container 1200px, padding 24px (16px บนจอเล็ก), gutter 24px,
section padding แนวตั้ง 80px (48px บนจอเล็ก), พื้นหลังสลับ ขาว / `#F3F4F6` เท่านั้น

**การ์ด** — ขาว เส้น 1px `#E5E7EB` มุม 12px เงา navy-tinted
variant accent ใช้เส้นทอง 3px ที่ **ขอบบน** ไม่ใช่ขอบซ้าย

**Motion** — 120ms สำหรับสี, 180ms สำหรับ transform/เงา, 280ms สำหรับการเผยเนื้อหา
ทั้งหมดใช้ `cubic-bezier(.2,.6,.2,1)` ปุ่มไม่ลอยขึ้นตอน hover แต่ขยับลง 1px ตอนกด
และหยุด transition ทั้งหมดเมื่อผู้ใช้ตั้งค่า `prefers-reduced-motion`

**Focus** — เส้นทอง 2px offset 2px บนปุ่ม ลิงก์ และ checkbox ทุกตัว

**เนื้อหา** — ภาษาไทยล้วน โทนทางการ เรียกผู้อ่านว่า “นักศึกษา”
หัวข้อเป็นวลีนาม ปุ่มเป็นคำกริยา ไม่มี emoji ไม่มีเครื่องหมายอัศเจรีย์
ใช้ `·` คั่น metadata และ `→` เป็นสัญลักษณ์นำไปข้างหน้าเท่านั้น

## สรุปสิ่งที่แก้จากโค้ดเดิม

| เดิม | ตาม design system |
|---|---|
| navy `#003087` / gold `#c8a84b` ที่ตั้งเอง | `--navy-800:#030AC0` / `--gold-500:#F2A900` |
| `linear-gradient` ที่ header, contact, progress bar | พื้นสีเรียบทั้งหมด (design system ไม่ใช้ gradient) |
| emoji 📌 📝 ⏳ ✅ 📞 🔍 ⏱ 📁 | ตัดออกทั้งหมด แทนด้วยป้ายตัวอักษร (`DRIVE`, `FORM`), แถบสี semantic และตัวเลขในวงกลม |
| “พร้อมยื่นคำร้อง!” | ตัดเครื่องหมายอัศเจรีย์ออก |
| Sarabun ทั้งหน้า | Kanit (display) + Sarabun (body) |
| `clamp()` สุ่มขนาดตัวอักษร | สเกล 12–44px ของ design system |
| section title ใช้ `border-left: 4px gold` | eyebrow (Kanit 12px tracked gold-600) + `h2` |
| การ์ดสรุป/หมายเหตุ ใช้ border ซ้ายสี | การ์ด accent ใช้เส้นทอง 3px ขอบบน · หมายเหตุใช้แถบ warning-50 |
| ปุ่มสีเขียว `#1a7a3a` | ปุ่ม primary (navy) และ outline ตาม `Button` ของ design system |
| ปุ่มลอยขึ้น `translateY(-1px)` ตอน hover | hover เข้มขึ้นหนึ่งขั้น · press ขยับลง 1px |
| กริดการ์ดดาวน์โหลด 4 ช่อง | `DocumentCard` แบบแถว เรียงคอลัมน์เดียว ตาม `DownloadScreen` |
| `role="main"` / `role="banner"` ซ้อนในหน้า WordPress | ใช้ `section` + `aria-labelledby` ตามลำดับหัวข้อ h1 → h2 → h3 |
| `role="alert"` + `aria-live="assertive"` | `role="status"` + `aria-live="polite"` |
| `style="..."` ปนใน markup | ย้ายเข้า class ทั้งหมด |
| `root.getElementById` (ไม่มีจริงบน Element) | `root.querySelector` · ผูก item ด้วย `closest('[data-doc-item]')` แทน id ที่ต้องไล่เลข |
