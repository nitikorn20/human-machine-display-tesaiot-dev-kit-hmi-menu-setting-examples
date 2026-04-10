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
2. กดแท็บ `WiFi` เพื่อเข้าหน้า `WiFi Scan List (EP05)`
3. กด `Scan WiFi` แล้วดูข้อความ `Status: Scanning...`
4. รอจน scan เสร็จ แล้วตรวจ `AP: <count> | Seq: <n>`
5. กด AP row เพื่อดูรายละเอียด `SSID / RSSI / Security` ใน hint label

## 5) Serial Check

ควรเห็น log ตามลำดับนี้ (ช่วงบูตอาจเห็น RADIO_READY ก่อนเข้า WiFi page):

1. `[WIFI_LIST] INIT`
2. `[WIFI_LIST] RADIO_READY`
3. `[WIFI_LIST] SCAN_START`
4. `[WIFI_LIST] SCAN_DONE count=... seq=...`
5. `[WIFI_LIST] SELECT ssid=... rssi=... sec=...`

## 6) จุดที่ปรับต่อยอดได้

1. ปรับจำนวน AP สูงสุดที่ `WIFI_SCAN_MAX_APS` ใน `wifi_scan_types.h`
2. ปรับรูปแบบข้อความแต่ละแถวใน `ui_wifi_list_page.c`
3. เพิ่มเงื่อนไขกรอง AP เช่น RSSI ขั้นต่ำ
4. เพิ่มปุ่ม scan ซ้ำอัตโนมัติ หรือ sort หลายแบบ

## 7) หมายเหตุ

ถ้า build แล้วเจอ `cy_wcm.h: No such file or directory` ให้รัน `make getlibs` ใน `proj_cm55` ก่อน แล้ว build ใหม่

