# Design and Implementation (Project Specific)

เอกสารนี้อธิบายโครงสร้างการออกแบบของ `ep05_wifi_list` ให้สอดคล้องกับโค้ดจริงในโปรเจค

## Design Goal

1. รักษาโครง Navigation shell จาก EP04 (Header / Tabs / Content / Footer)
2. แยกความรับผิดชอบเป็น 2 โมดูลหลัก: `WiFi Page UI` และ `Scan Service`
3. รองรับการทำงานแบบ asynchronous: กดปุ่ม -> เริ่ม scan -> callback รับผล -> UI update
4. วางฐานสำหรับ EP ถัดไป (connect และ save profile) โดยไม่เพิ่มความซับซ้อนเกิน Level 1

## Runtime Structure

1. Navigation Shell (`app_ui/nav`)
- จัด layout หลัก และ route ไปหน้า WiFi
- ควบคุมการสลับหน้าและสถานะ sidebar ผ่าน `menu_nav_logic.c`

2. WiFi List Page (`app_ui/wifi_list/ui_wifi_list_page.c`)
- สร้าง widget: status, count, ปุ่ม Scan, list box, hint label
- รับ event กด `Scan WiFi` และ event กด AP row
- ใช้ timer (`UI_WIFI_POLL_MS`) ตรวจการจบ scan

3. WiFi Scan Service (`app_ui/wifi_list/wifi_scan_service.c`)
- pre-init SDIO + WCM ตอนเริ่มระบบผ่าน `wifi_scan_service_preinit()`
- start scan ด้วย `cy_wcm_start_scan(...)`
- รับผลผ่าน callback แล้วเก็บลง `wifi_scan_ap_t[]`
- sort ตาม RSSI จากมากไปน้อยก่อนส่งให้ UI

## Responsibility by File

1. `proj_cm55/app_ui/nav/ui_menu_navigation.c`
- สร้าง shell UI และประกอบหน้า WiFi เข้าเมนู

2. `proj_cm55/app_ui/nav/menu_nav_logic.c`
- จัดการ active tab, sidebar expand/collapse, page switch
- ใช้ async apply เพื่อลดปัญหา race ตอนสลับหน้า

3. `proj_cm55/app_ui/wifi_list/ui_wifi_list_page.c`
- จัด layout หน้า WiFi list
- แสดงสถานะ scan และ render รายการ AP
- แสดงรายละเอียด AP ที่ผู้ใช้เลือก

4. `proj_cm55/app_ui/wifi_list/wifi_scan_service.c`
- workflow scan จริงบน CM55 single-core
- state: `radio_ready`, `scanning`, `scan_done_pending`, `scan_error_pending`

5. `proj_cm55/app_ui/wifi_list/wifi_scan_types.h`
- กำหนดชนิดข้อมูล AP และจำนวนสูงสุด (`WIFI_SCAN_MAX_APS`)

## Design Notes

1. EP05 เน้น scan flow จริง แต่ยังไม่เชื่อมขั้นตอน connect/save
2. ตัด dependency ที่ไม่จำเป็นของ EP นี้ด้วย `CY_IGNORE += $(SEARCH_secure-sockets)`
3. โทนสีและ spacing ควบคุมจาก `app_ui/nav/ui_menu_layout.h` เพื่อให้สอนปรับ UI ได้ง่าย


