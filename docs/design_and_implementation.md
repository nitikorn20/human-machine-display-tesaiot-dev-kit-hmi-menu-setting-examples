# Design and Implementation (Project Specific)

เอกสารนี้สรุปแนวคิดการออกแบบของ `ep04_menu_navigation` ตามโค้ดล่าสุด

## Design Goal

1. สร้างตัวอย่างเมนูนำทางที่ใช้งานง่ายสำหรับ Level 1
2. แยก `UI Construction` ออกจาก `Navigation Logic` ให้ชัด
3. ใช้ `lv_menu` เพื่อสอน sidebar แบบย่อ/ขยาย
4. ใช้โครง `Header / Top Tabs / Content / Footer` เพื่อเอาไปต่อยอดได้ทันที

## Runtime Structure

1. Header
- ปุ่ม `Settings` สำหรับย่อ/ขยาย sidebar
- ชื่อหน้า `Menu Navigation`

2. Top Tabs
- `Home / WiFi / Display / Info / Back`
- ใช้นำทางหลักแบบเห็นตลอดเวลา

3. Content
- ใช้ `lv_menu` เป็นแกนกลาง
- ทุกหน้า (`home/wifi/display/device`) เป็น full-content panel

4. Sidebar
- มีเมนู `WiFi / Display / Device` สำหรับสลับหน้า
- ใช้วิธี hide/show container แทน detach sidebar ออก

5. Footer
- status label ชิดซ้าย
- logo ชิดขวา (มี nudge เล็กน้อย)

## Responsibility by File

1. `proj_cm55/app_ui/nav/ui_menu_layout.h`
- รวมค่าหน้าตา/สี/ขนาดทั้งหมด

2. `proj_cm55/app_ui/nav/ui_menu_navigation.c`
- สร้าง widget ทั้งหมด
- ผูก callback เข้ากับ logic

3. `proj_cm55/app_ui/nav/menu_nav_logic.c`
- คุมการเปลี่ยนหน้า
- คุมการเปิด/ปิด sidebar
- คุม active highlight
- คุมข้อความ status และ serial log
- ใช้ deferred page switch (`lv_async_call`) เพื่อลด race หลัง toggle sidebar

4. `proj_cm55/app_ui/nav/menu_nav_logic.h`
- enum/state/callback API สำหรับ navigation

## Notes

1. ตัวอย่างนี้ intentionally เรียบง่ายเพื่อการสอน
2. การต่อยอด EP ถัดไปให้เพิ่ม widget จริงในหน้า WiFi/Display/Device
3. ถ้าจะปรับธีมหรือ spacing ให้เริ่มจาก `ui_menu_layout.h` ก่อน
4. เวอร์ชันสอนปิด debug log เชิงวิเคราะห์ เพื่อให้อ่าน serial log ง่าย