# EP05 WiFi List (HMI Menu & Setting)

ตัวอย่างนี้สอนการทำหน้า `WiFi Scan List` บน LVGL โดยใช้โครง `Menu Navigation` จาก EP04 และเปลี่ยนมาใช้การสแกน WiFi จริงผ่าน WCM บน CM55 แบบ single-core

## เป้าหมายการเรียนรู้

1. เข้าใจการแยกส่วน `UI Page` และ `Scan Service`
2. เรียกสแกน WiFi จริง แล้วอัปเดตรายการ AP แบบ dynamic
3. อ่านค่า `SSID / RSSI / Security` และแสดงบน HMI
4. เตรียมต่อยอดไป EP ถัดไปเรื่อง connect และ save profile

## ไฟล์สำคัญของโปรเจค

1. `proj_cm55/main.c`
2. `proj_cm55/app_ui/nav/ui_menu_navigation.c`
3. `proj_cm55/app_ui/nav/menu_nav_logic.c`
4. `proj_cm55/app_ui/nav/ui_menu_layout.h`
5. `proj_cm55/app_ui/wifi_list/ui_wifi_list_page.c`
6. `proj_cm55/app_ui/wifi_list/ui_wifi_list_page.h`
7. `proj_cm55/app_ui/wifi_list/wifi_scan_service.c`
8. `proj_cm55/app_ui/wifi_list/wifi_scan_service.h`
9. `proj_cm55/app_ui/wifi_list/wifi_scan_types.h`
10. `proj_cm55/app_ui/assets/app_logo.c`
11. `proj_cm55/Makefile`

## ภาพรวมการทำงาน

1. ผู้ใช้เข้าแท็บ `WiFi` ในเมนูหลัก
2. กดปุ่ม `Scan WiFi`
3. `wifi_scan_service_start(...)` เรียก WCM scan (`cy_wcm_start_scan`)
4. callback รับผล AP และเก็บลงรายการ
5. timer ฝั่ง UI เรียก `wifi_scan_service_process(...)` เพื่อตรวจว่า scan เสร็จหรือยัง
6. เมื่อเสร็จ จะ render รายการ AP ใหม่ และกดเลือกแต่ละแถวเพื่อดูรายละเอียด

## วิธีใช้งานแบบสั้น (Workshop)

### Step 1: ดึง dependencies ให้ครบ (ที่ `proj_cm55`)

```bash
make getlibs
```

### Step 2: Build และ program (CM55)

```bash
make build
make program
```

### Step 3: ทดสอบบนบอร์ด

1. หน้าแรกขึ้น `Home`
2. กดแท็บ `WiFi` เพื่อเข้า `WiFi Scan List (EP05)`
3. กด `Scan WiFi` แล้วสถานะเป็น `Scanning...`
4. เมื่อสแกนเสร็จ จะเห็น AP list และ `AP: <count> | Seq: <n>`
5. กด AP row เพื่อดูรายละเอียดที่ hint label

## Serial Log ที่ควรเห็น

1. `[WIFI_LIST] INIT`
2. `[WIFI_LIST] RADIO_READY`
3. `[WIFI_LIST] SCAN_START`
4. `[WIFI_LIST] SCAN_DONE count=... seq=...`
5. `[WIFI_LIST] SELECT ssid=... rssi=... sec=...`

## หมายเหตุสำคัญ

1. EP05 เน้น scan list เท่านั้น ยังไม่รวมขั้นตอน connect/save profile
2. มีการ pre-init WiFi stack ตอนเริ่มระบบใน `cm55_gfx_task` (`wifi_scan_service_preinit`) เพื่อลดอาการหน่วงตอนกด Scan ครั้งแรก
3. ใน `proj_cm55/Makefile` มี `CY_IGNORE += $(SEARCH_secure-sockets)` เพื่อหลีกเลี่ยงการดึงชั้น TLS socket ที่ไม่ใช้ใน EP นี้
4. หาก build เจอ `cy_wcm.h` ไม่พบ ให้รัน `make getlibs` ใน `proj_cm55` ก่อน

## เอกสารประกอบ

1. [System Overview](docs/SYSTEM_OVERVIEW_AND_FLOW_TH.md)
2. [Troubleshooting](docs/TROUBLESHOOTING_TH.md)
3. [Design and Implementation](docs/design_and_implementation.md)
4. [Using the Code Example](docs/using_the_code_example.md)
5. [References](docs/REFERENCES_TH.md)



