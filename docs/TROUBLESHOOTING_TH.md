# Troubleshooting (TH)

## ปัญหา 1: กด `Use This AP` แล้วไม่ไปหน้า Profile

สาเหตุที่พบบ่อย:
1. ยังไม่ได้เลือก AP row
2. scan ยังไม่เสร็จ

แนวทางตรวจ:
1. เช็กว่า hint ขึ้นข้อความให้เลือก AP ก่อน
2. ดู log `[WIFI_LIST] USE_AP_OK`

## ปัญหา 2: keyboard ไม่ขึ้นตอนพิมพ์

สาเหตุที่พบบ่อย:
1. ไม่ได้แตะ input field
2. keyboard ถูกซ่อนจาก event `READY/CANCEL`

แนวทางแก้:
1. แตะที่ `SSID` หรือ `Password` ใหม่
2. ตรวจว่ามี bind event `LV_EVENT_CLICKED / LV_EVENT_FOCUSED` กับ textarea

## ปัญหา 3: กด Save แล้วไม่ผ่าน

สาเหตุที่พบบ่อย:
1. SSID ว่าง
2. Security ไม่ใช่ OPEN แต่ password ว่าง

แนวทางแก้:
1. ตรวจค่าใน input ให้ครบก่อน Save
2. ดู status label ที่หน้า Profile

## ปัญหา 4: Load ไม่เจอข้อมูล

สาเหตุที่พบบ่อย:
1. ยังไม่เคย Save
2. NVM record header/CRC ไม่ผ่าน

แนวทางตรวจ:
1. ดู log `[PROFILE] LOAD_EMPTY` หรือ `[PROFILE] CRC_FAIL`
2. Save ใหม่ แล้ว Load ซ้ำ

## ปัญหา 5: Build error `cy_wcm.h: No such file or directory`

แนวทางแก้:
1. รัน `make getlibs` ใน `proj_cm55`
2. รัน `make build_proj` ใหม่