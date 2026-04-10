# Troubleshooting (TH)

## ปัญหา 1: เปิดเครื่องแล้วไม่ auto connect

สาเหตุที่พบบ่อย:
1. ยังไม่เคย Save profile
2. `auto_connect` ใน profile เป็น false
3. SSID หรือ password ไม่ถูกต้อง

แนวทางตรวจ:
1. ไปหน้า Profile แล้วกด `Load` เพื่อตรวจข้อมูล
2. ดู log `[WIFI_CONN] CONNECT_START` และ `CONNECT_FAIL`

## ปัญหา 2: กด Connect Saved แล้วไม่เชื่อม

สาเหตุที่พบบ่อย:
1. SSID ว่าง
2. Security ไม่ใช่ OPEN แต่ password ว่าง

แนวทางแก้:
1. ใส่ข้อมูลให้ครบแล้ว Save ใหม่
2. ตรวจ `Last conn` บน Home และ log `CONNECT_FAIL`

## ปัญหา 3: หลุดเน็ตแล้วไม่ reconnect

สาเหตุที่พบบ่อย:
1. ผู้ใช้เพิ่งกด Disconnect (manual disconnect จะปิด reconnect)
2. profile ไม่ valid สำหรับ reconnect

แนวทางตรวจ:
1. ดู log `[WIFI_CONN] RECONNECT_SCHEDULED`
2. ถ้าไม่มี ให้กด `Retry` ที่ Home

## ปัญหา 4: ขึ้น Connected แต่ Internet เป็น No Internet

สาเหตุที่พบบ่อย:
1. gateway ping fail ต่อเนื่อง
2. ต่อ AP ได้แต่ upstream internet มีปัญหา

แนวทางตรวจ:
1. ดูค่า `Ping Fail` บน Home
2. ดู log `[WIFI_CONN] INTERNET_DOWN` และค่า `Last ping`

## ปัญหา 5: กด Scan แล้วไม่ทำงาน (ถูกบล็อก)

สาเหตุ:
1. ตอนนั้นระบบอยู่ในช่วง connect/reconnect/disconnect

แนวทางตรวจ:
1. ดู hint บนหน้า WiFi Scan
2. ดู log `[WIFI_LIST] SCAN_BLOCKED conn_busy`
3. รอ state กลับมาปกติแล้วกด Scan ใหม่

## ปัญหา 6: Build error `cy_wcm.h: No such file or directory`

แนวทางแก้:
1. รัน `make getlibs` ใน `proj_cm55`
2. รัน `make build_proj` ใหม่
