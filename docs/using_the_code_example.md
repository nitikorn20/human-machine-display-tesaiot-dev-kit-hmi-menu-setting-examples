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

1. เปิดบอร์ดแล้วเข้าหน้า `Home`
2. เข้าแท็บ `WiFi Scan`
3. กด `Scan WiFi` และเลือก AP row
4. กด `Use This AP` เพื่อไปหน้า `WiFi Profile`
5. พิมพ์ password ผ่าน keyboard แล้วกด `Save`
6. กด `Load` และ `Clear` เพื่อทดสอบ NVM

## 5) Serial Check

ควรเห็น log ประมาณนี้:

1. `[WIFI_LIST] SCAN_START`
2. `[WIFI_LIST] SCAN_DONE ...`
3. `[WIFI_LIST] USE_AP_OK`
4. `[PROFILE] SAVE_OK`
5. `[PROFILE] LOAD_OK`
6. `[PROFILE] CLEAR_OK`

## 6) จุดที่ปรับต่อยอดได้

1. เพิ่ม validation ความยาวรหัสผ่านตาม policy
2. เพิ่มปุ่ม show/hide password
3. เพิ่ม connect จริงใน EP ถัดไปโดยอ่านค่าจาก profile store

## 7) หมายเหตุ

ถ้า build เจอ `cy_wcm.h: No such file or directory` ให้รัน `make getlibs` ใน `proj_cm55` ก่อน แล้ว build ใหม่