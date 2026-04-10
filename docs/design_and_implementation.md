# Design and Implementation (Project Specific)

เอกสารนี้สรุปการออกแบบของ `ep06_wifi_profile_nvm` ให้ตรงกับโค้ดจริง

## Design Goal

1. แยกหน้าสแกน WiFi ออกจากหน้าจัดการโปรไฟล์ เพื่อจัด layout ง่ายบนจอเล็ก
2. ใช้ keyboard เฉพาะตอน input password เพื่อ UX ชัดเจน
3. บันทึกโปรไฟล์แบบปลอดภัยด้วย `magic + version + payload_len + crc32`
4. คงโครง CM55 single-core และไม่พึ่ง IPC

## Runtime Structure

1. Navigation Shell (`app_ui/nav`)
- Header / Top tabs / Sidebar / Content / Footer
- route ระหว่าง `Home`, `WiFi Scan`, `WiFi Profile`

2. WiFi Scan Page (`app_ui/wifi_list`)
- scan AP จริงผ่าน WCM
- แสดงรายการ SSID/RSSI/Security
- ปุ่ม `Use This AP` ส่งค่า AP ไปหน้า Profile

3. WiFi Profile Page (`app_ui/wifi_profile/ui_wifi_profile_page.c`)
- input `SSID`, `Password`, `Security`, `Auto Connect`
- keyboard เปิดเฉพาะตอนแตะ input
- ปุ่ม `Save`, `Load`, `Clear`

4. Profile Store Service (`app_ui/wifi_profile/wifi_profile_store.c`)
- ใช้ `user_nvm` ของ CM55 (`CYMEM_CM55_0_user_nvm_C_START`)
- read/write ด้วย `Cy_RRAM_TSReadByteArray` และ `Cy_RRAM_NvmWriteByteArray`
- validate ก่อน load ด้วย header + CRC

## Data Record (NVM)

1. Header: `magic`, `version`, `payload_len`, `crc32`, `valid`
2. Payload: `ssid`, `password`, `security`, `auto_connect`
3. ขนาด slot: 256 bytes

## Responsibility by File

1. `proj_cm55/app_ui/nav/ui_menu_navigation.c`
- ประกอบ shell ทั้งหมด และ bind callback ข้ามหน้า

2. `proj_cm55/app_ui/nav/menu_nav_logic.c`
- จัดการ active tab, sidebar toggle, async page switching

3. `proj_cm55/app_ui/wifi_list/ui_wifi_list_page.c`
- scan UI + AP list + เลือก AP ส่งไปหน้า Profile

4. `proj_cm55/app_ui/wifi_profile/ui_wifi_profile_page.c`
- form UI + keyboard + ปุ่ม Save/Load/Clear

5. `proj_cm55/app_ui/wifi_profile/wifi_profile_store.c`
- logic NVM load/save/clear + CRC validation

## Design Notes

1. ถ้ายังไม่มี profile ใน NVM จะเริ่มที่หน้า Home
2. ตอนเริ่มระบบจะโหลดค่า profile เพื่อเติมฟอร์ม แต่ยังคงเริ่มหน้า Home ตาม UX ล่าสุด
3. เพื่อสอนง่าย EP06 ตั้งใจทำให้ `Scan` และ `NVM` เป็น 2 หน้าแยก
