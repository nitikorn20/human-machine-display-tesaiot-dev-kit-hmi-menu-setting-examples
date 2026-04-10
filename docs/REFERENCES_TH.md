# References (TH)

## เอกสารหลัก

1. LVGL Documentation 9.2: https://docs.lvgl.io/9.2/
2. ModusToolbox software guide: https://infineon.github.io/modustoolbox-software/
3. Wi-Fi Connection Manager API (WCM): เอกสารในชุด ModusToolbox connectivity middleware

## เอกสารอ้างอิงจากโปรเจค

1. `proj_cm55/app_ui/wifi_conn/wifi_connection_service.c`
2. `proj_cm55/app_ui/wifi_conn/ui_wifi_status_page.c`
3. `proj_cm55/app_ui/wifi_list/wifi_scan_service.c`
4. `proj_cm55/app_ui/wifi_list/ui_wifi_list_page.c`
5. `proj_cm55/app_ui/wifi_profile/wifi_profile_store.c`
6. `proj_cm55/app_ui/wifi_profile/ui_wifi_profile_page.c`
7. `proj_cm55/app_ui/nav/menu_nav_logic.c`

## หมายเหตุสำหรับ EP07

1. โค้ดสาธิตใช้ CM55 single-core flow
2. เน้น WiFi manager ใช้งานจริง: scan/connect/reconnect/profile nvm
3. ตัด sidebar และส่วนสาธิตที่ไม่จำเป็นออกเพื่อให้ผู้เรียนตามได้ง่าย
