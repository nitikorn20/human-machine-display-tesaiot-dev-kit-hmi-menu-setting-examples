# Troubleshooting (TH)

## ปัญหา 1: กด `Scan WiFi` แล้วรายการไม่ขึ้น

สาเหตุที่พบบ่อย:
1. scan ยังไม่เสร็จ แต่ยังไม่ได้รอ timer poll
2. callback ไม่ถูกเรียกเพราะเริ่ม scan ไม่สำเร็จ

แนวทางตรวจ:
1. ดู status ว่าขึ้น `Status: Scanning...` หรือไม่
2. เช็ก serial log ว่ามี `[WIFI_LIST] SCAN_START` และ `[WIFI_LIST] SCAN_DONE ...` หรือไม่

## ปัญหา 2: Build error `cy_wcm.h: No such file or directory`

สาเหตุที่พบบ่อย:
1. ยังไม่ได้ดึง WiFi middleware dependencies

แนวทางแก้:
1. รัน `make getlibs` ในโฟลเดอร์ `proj_cm55`
2. รัน `make build_proj` ใหม่ (ใน `proj_cm55`)

## ปัญหา 3: ปุ่ม Scan ถูก disable แล้วไม่กลับมา

สาเหตุที่พบบ่อย:
1. scan ยังไม่จบ (ยังไม่มี done/error)
2. ไม่ได้เรียก `wifi_scan_service_process(...)` จาก timer

แนวทางตรวจ:
1. ตรวจว่ามี `lv_timer_create(ui_wifi_poll_timer_cb, ...)`
2. ตรวจว่าใน timer callback มี `lv_obj_clear_state(s_ctx.scan_btn, LV_STATE_DISABLED)` ตอน scan จบ

## ปัญหา 4: กด AP row แล้ว hint label ไม่เปลี่ยน

สาเหตุที่พบบ่อย:
1. row button ไม่ได้ bind callback
2. ดัชนีจาก `user_data` ไม่ตรงกับรายการ AP

แนวทางแก้:
1. ตรวจ `lv_obj_add_event_cb(... ui_wifi_ap_item_click_cb ...)`
2. ตรวจการส่งค่า `(void *)(uintptr_t)(i + 1U)` และ parse index ใน callback

## ปัญหา 5: build ผ่าน แต่ scan start fail

สาเหตุที่พบบ่อย:
1. วิทยุยัง init ไม่ครบ
2. สภาพแวดล้อมไม่มี AP ให้ค้นหา

แนวทางตรวจ:
1. ดู log `[WIFI_LIST] RADIO_READY` ก่อน `SCAN_START`
2. ทดสอบในพื้นที่ที่มี WiFi หลาย SSID
3. กด scan ซ้ำและดู `SCAN_START_FAIL`/`SCAN_ERROR` ใน serial

## ปัญหา 6: ตอนเลื่อน list แล้วขอบ row ดูเหมือนล้นออกนอกกรอบ

สาเหตุที่พบบ่อย:
1. list มี momentum/elastic ทำให้เห็น edge ระหว่างเฟรม
2. row มี style บางอย่าง (shadow/outline/translate) ที่วาดเกินขอบ

แนวทางแก้:
1. ตั้ง list เป็นเลื่อนแนวตั้งอย่างเดียว และปิด `SCROLL_ELASTIC` / `SCROLL_MOMENTUM`
2. ปิด `OVERFLOW_VISIBLE` ที่ list และ row
3. ปิด shadow/outline ของ row เพื่อให้ clipping เสถียรขึ้น
