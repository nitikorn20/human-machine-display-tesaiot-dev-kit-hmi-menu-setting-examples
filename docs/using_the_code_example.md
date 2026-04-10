# Using the Code Example (Project Specific)

## 1) เตรียม dependencies

```bash
make getlibs
```

## 2) Build (CM55)

```bash
make build_proj
```

## 3) Program (CM55)

```bash
make program_proj
```

## 4) Runtime Check

1. บูตบอร์ดและตรวจว่าเริ่มที่หน้า `Home`
2. ไปหน้า `WiFi Profile` แล้ว Save profile (เปิด Auto Connect ถ้าต้องการ)
3. กลับหน้า Home แล้วกด `Connect Saved`
4. ตรวจว่าขึ้น `Connected` และมี IP
5. ทดสอบ `Disconnect` แล้วกด `Retry`
6. ปิด AP เพื่อดู reconnect backoff อัตโนมัติ
7. ดู `Internet` และ `Ping Fail` ว่าอัปเดตตามสถานะจริง

## 5) Serial Check

ควรเห็น log หลักประมาณนี้:

1. `[WIFI_CONN] INIT_OK`
2. `[WIFI_CONN] CONNECT_START ...`
3. `[WIFI_CONN] CONNECT_OK` หรือ `CONNECT_FAIL`
4. `[WIFI_CONN] RECONNECT_SCHEDULED ...`
5. `[WIFI_CONN] INTERNET_OK` / `[WIFI_CONN] INTERNET_DOWN`
6. `[WIFI_CONN] DISCONNECT_OK`
7. `[WIFI_LIST] SCAN_BLOCKED conn_busy` (เมื่อกด scan ในช่วง transition state)

## 6) หมายเหตุการใช้งาน Scan

1. ระบบจะบล็อก scan เฉพาะช่วงกำลัง connect/reconnect/disconnect
2. เมื่อเชื่อมต่ออยู่ (Connected) ยัง scan ได้ เพื่อเลือก AP ใหม่ได้สะดวก

## 7) จุดที่ปรับต่อยอดได้

1. เพิ่ม policy reconnect ตามประเภท security/network profile
2. เพิ่ม connect timeout policy ตามสภาพแวดล้อมจริง
3. เพิ่ม diagnostics page (gateway RTT trend, packet loss)

## 8) หมายเหตุ

ถ้า build เจอ `cy_wcm.h: No such file or directory` ให้รัน `make getlibs` ใน `proj_cm55` ก่อน แล้ว build ใหม่
