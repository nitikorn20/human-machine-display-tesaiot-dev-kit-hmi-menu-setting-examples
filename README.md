# EP06 WiFi Profile NVM (HMI Menu & Setting)

ตัวอย่างนี้ต่อยอดจาก EP05 โดยแยกเป็น 2 หน้าใช้งานชัดเจน

1. `WiFi Scan` สำหรับสแกนและเลือก AP
2. `WiFi Profile` สำหรับพิมพ์รหัสผ่านผ่าน LVGL keyboard และบันทึก/โหลด/ลบข้อมูลใน NVM

## เป้าหมายการเรียนรู้

1. เชื่อมหน้า Scan -> Profile ด้วย event callback
2. ใช้ `lv_textarea + lv_keyboard` สำหรับ input จริง
3. บันทึกโปรไฟล์ WiFi ลง NVM แบบมี header + CRC
4. โหลดค่าเดิมตอนเปิดระบบเพื่อเติมฟอร์ม โดยหน้าเริ่มต้นยังคงเป็น Home

## ไฟล์สำคัญ

1. `proj_cm55/main.c`
2. `proj_cm55/app_ui/nav/ui_menu_navigation.c`
3. `proj_cm55/app_ui/nav/menu_nav_logic.c`
4. `proj_cm55/app_ui/wifi_list/ui_wifi_list_page.c`
5. `proj_cm55/app_ui/wifi_list/wifi_scan_service.c`
6. `proj_cm55/app_ui/wifi_profile/ui_wifi_profile_page.c`
7. `proj_cm55/app_ui/wifi_profile/wifi_profile_store.c`
8. `proj_cm55/app_ui/wifi_profile/wifi_profile_types.h`
9. `proj_cm55/Makefile`

## Flow การทำงาน

1. กดแท็บ `WiFi Scan` แล้วสแกน AP
2. เลือกแถว AP แล้วกด `Use This AP`
3. ระบบเปิดหน้า `WiFi Profile` และเติม `SSID/Security`
4. พิมพ์ password จาก keyboard
5. กด `Save` เพื่อเก็บ NVM, `Load` เพื่อดึงค่าเดิม, `Clear` เพื่อลบ

## วิธีใช้งานแบบสั้น (Workshop)

### Step 1: ดึง dependencies (ที่ `proj_cm55`)

```bash
make getlibs
```

### Step 2: Build และ Program (CM55)

```bash
make build_proj
make program_proj
```

### Step 3: ทดสอบบนบอร์ด

1. เข้าหน้า `WiFi Scan` และกด `Scan WiFi`
2. เลือก AP แล้วกด `Use This AP`
3. พิมพ์ password ที่หน้า `WiFi Profile`
4. กด `Save` แล้วสังเกต status `Profile saved to NVM`
5. กด `Load` เพื่อตรวจว่าอ่านค่ากลับมาได้
6. กด `Clear` เพื่อล้างข้อมูล

## Serial Log ที่ควรเห็น

1. `[WIFI_LIST] SCAN_START`
2. `[WIFI_LIST] SCAN_DONE ...`
3. `[WIFI_LIST] USE_AP_OK`
4. `[PROFILE] SAVE_OK` หรือ `[PROFILE] SAVE_SKIP_SAME`
5. `[PROFILE] LOAD_OK` / `[PROFILE] LOAD_EMPTY`
6. `[PROFILE] CLEAR_OK`

## หมายเหตุสำคัญ

1. EP06 ยังไม่ทำ connect จริง เน้น scan + profile NVM
2. keyboard จะเปิดเฉพาะตอนแตะ input
3. ถ้า build เจอ `cy_wcm.h` ไม่พบ ให้รัน `make getlibs` ใน `proj_cm55` ก่อน

## เอกสารประกอบ

1. [System Overview](docs/SYSTEM_OVERVIEW_AND_FLOW_TH.md)
2. [Troubleshooting](docs/TROUBLESHOOTING_TH.md)
3. [Design and Implementation](docs/design_and_implementation.md)
4. [Using the Code Example](docs/using_the_code_example.md)
5. [References](docs/REFERENCES_TH.md)
