# EP07 Final WiFi Manager (HMI Menu & Setting)

EP07 เป็นตัวอย่างสรุปสำหรับใช้งานจริงของ WiFi Manager บน CM55 single-core

1. `Home` = Runtime status + ปุ่มควบคุม `Connect Saved / Disconnect / Retry`
2. `WiFi Scan` = สแกน AP จริงและเลือก AP ไปหน้า Profile
3. `WiFi Profile` = จัดการ SSID/Password/Security/Auto Connect + Save/Load/Clear NVM

## เป้าหมายการเรียนรู้

1. ออกแบบ service แยกจาก UI และสื่อสารผ่าน snapshot
2. ทำ auto connect ตอนบูตจาก profile ที่บันทึกใน NVM
3. ทำ reconnect backoff หลัง link หลุด (1s/2s/5s/10s)
4. แสดง internet health ผ่าน gateway ping บนหน้า Home
5. กันงานชนกันด้วย command queue และ scan guard

## ไฟล์สำคัญ

1. `proj_cm55/main.c`
2. `proj_cm55/app_ui/nav/ui_menu_navigation.c`
3. `proj_cm55/app_ui/nav/menu_nav_logic.c`
4. `proj_cm55/app_ui/wifi_conn/wifi_connection_service.c`
5. `proj_cm55/app_ui/wifi_conn/ui_wifi_status_page.c`
6. `proj_cm55/app_ui/wifi_list/ui_wifi_list_page.c`
7. `proj_cm55/app_ui/wifi_list/wifi_scan_service.c`
8. `proj_cm55/app_ui/wifi_profile/ui_wifi_profile_page.c`
9. `proj_cm55/app_ui/wifi_profile/wifi_profile_store.c`

## Runtime Flow

1. Boot -> init connection service (ภายใน preinit WiFi stack)
2. เปิดหน้า `Home` และโหลด profile จาก NVM
3. ถ้า `auto_connect=true` -> queue connect อัตโนมัติ
4. ถ้าหลุด AP -> schedule reconnect แบบ backoff
5. ระหว่างเชื่อมต่อแล้ว -> ping gateway เป็นช่วงเวลาเพื่ออัปเดต `Internet`/`Ping Fail`
6. ถ้าผู้ใช้กด `Disconnect` -> หยุด reconnect จนกว่าจะกด connect/retry ใหม่

## นโยบาย Scan Guard (สำคัญ)

1. บล็อกปุ่ม Scan เฉพาะสถานะ `Connecting`, `Reconnect Wait`, `Disconnecting`
2. อนุญาตให้ Scan ได้เมื่อ `Connected` เพื่อให้ผู้ใช้ดู AP อื่นได้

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

1. ไปหน้า `WiFi Profile` แล้ว Save profile
2. เปิด `Auto Connect` และ Save
3. รีบูตบอร์ด -> ตรวจว่า Home เชื่อมต่ออัตโนมัติ
4. ทดสอบ `Disconnect` และ `Retry`
5. ปิด/เปิด AP เพื่อดู reconnect
6. ดู `Internet` และ `Ping Fail` บน Home

## Serial Log ที่ควรเห็น

1. `[WIFI_CONN] INIT_OK`
2. `[WIFI_CONN] CONNECT_START ...`
3. `[WIFI_CONN] CONNECT_OK` หรือ `CONNECT_FAIL`
4. `[WIFI_CONN] RECONNECT_SCHEDULED ...`
5. `[WIFI_CONN] INTERNET_OK` / `[WIFI_CONN] INTERNET_DOWN`
6. `[WIFI_CONN] DISCONNECT_OK`
7. `[WIFI_LIST] SCAN_BLOCKED conn_busy` (เมื่อกด scan ในช่วง transition state)

## หมายเหตุสำคัญ

1. EP07 ตัด sidebar/menu ย่อขยายออกเพื่อลดความซับซ้อนของตัวอย่าง
2. การเชื่อมต่อใช้ profile ล่าสุดจาก NVM
3. หาก build เจอ `cy_wcm.h` ไม่พบ ให้รัน `make getlibs` ก่อน

## เอกสารประกอบ

1. [System Overview](docs/SYSTEM_OVERVIEW_AND_FLOW_TH.md)
2. [Troubleshooting](docs/TROUBLESHOOTING_TH.md)
3. [Design and Implementation](docs/design_and_implementation.md)
4. [Using the Code Example](docs/using_the_code_example.md)
5. [References](docs/REFERENCES_TH.md)
