# EP04 Menu Navigation (HMI Menu & Setting)

เอกสารนี้ใช้กับตัวอย่าง `ep04_menu_navigation` เวอร์ชันปัจจุบัน (LVGL v9.2, Level 1)

## เป้าหมาย

1. เข้าใจโครงหน้า `Header / Top Tabs / Content / Footer`
2. เปลี่ยนหน้าได้จากทั้ง Top Tabs และ Sidebar
3. ใช้ `lv_menu` ทำ sidebar ที่ย่อ/ขยายได้
4. เข้าใจการทำ active highlight ตามหน้าปัจจุบัน

## โครงไฟล์ที่ใช้จริง

1. `proj_cm55/app_ui/nav/ui_menu_navigation.c`
2. `proj_cm55/app_ui/nav/menu_nav_logic.c`
3. `proj_cm55/app_ui/nav/menu_nav_logic.h`
4. `proj_cm55/app_ui/nav/ui_menu_layout.h`
5. `proj_cm55/app_ui/assets/app_logo.c`
6. `proj_cm55/app_ui/assets/app_logo.h`
7. `proj_cm55/main.c`

## ภาพรวมการทำงาน

1. ปุ่ม `Settings` ใน Header ใช้ย่อ/ขยาย Sidebar
2. Top Tabs (`Home/WiFi/Display/Info`) เปลี่ยนหน้าหลักได้ทันที
3. ปุ่ม `Back` กลับไปหน้า `Home`
4. Sidebar มีเมนู 3 รายการ (`WiFi/Display/Device`)
5. Footer แสดงสถานะหน้า + โลโก้ (ซ้าย/ขวา)

## ลำดับ Workshop (แนะนำ)

### Step 1: ตรวจ entrypoint

- ตรวจ `main.c` ว่าเรียก `ui_menu_navigation_create()`

### Step 2: อ่านโครง UI จาก `ui_menu_navigation.c`

- ส่วนที่ต้องสังเกต:
1. สร้าง `header`
2. สร้าง `top_nav`
3. สร้าง `content` และ `lv_menu`
4. สร้าง `footer`

### Step 3: อ่านโครงหน้าเต็ม content

- ฟังก์ชันหลัก: `create_full_content_page(...)`
- ทุก `page_xxx` ใช้ panel เต็มพื้นที่เท่ากัน

### Step 4: อ่านโครง sidebar

- ฟังก์ชันหลัก: `create_sidebar_link(...)`
- Sidebar ใช้ลิงก์เมนู 3 รายการสำหรับสลับหน้า

### Step 5: อ่าน logic นำทาง

- ไฟล์: `menu_nav_logic.c`
- ฟังก์ชันสำคัญ:
1. `menu_nav_set_page(...)`
2. `menu_nav_apply_sidebar_state(...)`
3. `menu_nav_apply_active_state(...)`
4. `menu_nav_queue_page_switch(...)` (ใช้ deferred switch ลดโอกาสค้างหลัง toggle sidebar)

### Step 6: ปรับหน้าตาจาก layout เดียว

- แก้ใน `ui_menu_layout.h` เท่านั้น เช่น:
1. สี
2. ขนาดปุ่ม
3. ระยะ padding
4. สเกลโลโก้

### Step 7: Build และทดสอบ

```bash
make build
make program
```

## เช็กลิสต์ผลลัพธ์บนบอร์ด

1. หน้าจอเริ่มที่ `Home`
2. Top Tabs กดเปลี่ยนหน้าได้ครบ
3. `Settings` เปิด/ปิด Sidebar ได้
4. เมนูใน Sidebar กดเปลี่ยนหน้าได้
5. Active highlight ตรงกับหน้าปัจจุบัน
6. Footer: ข้อความอยู่ซ้าย โลโก้อยู่ขวา
7. ไม่มีการซ้อนทับที่ทำให้กดปุ่มไม่ได้

## Serial Log

ตั้งค่าใน `menu_nav_logic.c`:

```c
#define MENU_NAV_LOG_ENABLE (1)
```

ตัวอย่าง log (เวอร์ชันสอน):

1. `[MENU_NAV] INIT ...`
2. `[MENU_NAV] PAGE -> ...`
3. `[MENU_NAV] SIDEBAR expanded/collapsed`
4. `[MENU_NAV] BACK -> Home`
5. `[MENU_NAV] BACK ignored (already Home)`

หมายเหตุ: ในโค้ดปัจจุบันปิด log debug เชิงวิเคราะห์แล้ว (`[TOUCH]`, `[STATE]`, `[CB]`)

## เอกสารเสริม

1. [System Overview](docs/SYSTEM_OVERVIEW_AND_FLOW_TH.md)
2. [Troubleshooting](docs/TROUBLESHOOTING_TH.md)
3. [Design and Implementation](docs/design_and_implementation.md)
4. [Using the Code Example](docs/using_the_code_example.md)
5. [References](docs/REFERENCES_TH.md)