# System Overview And Flow (TH)

เอกสารนี้สรุปภาพรวมระบบของ `ep06_wifi_profile_nvm`

## โครงหลักของระบบ

```mermaid
flowchart LR
    A[Home] --> B[WiFi Scan Page]
    B --> C[Select AP]
    C --> D[Use This AP]
    D --> E[WiFi Profile Page]
    E --> F[LVGL Keyboard Input]
    E --> G[Save / Load / Clear]
    G --> H[(CM55 user_nvm)]
```

## Flow หลัก

1. เริ่มจากหน้า Home
2. เข้า `WiFi Scan` แล้วกด Scan
3. เลือก AP และกด `Use This AP`
4. ไปหน้า `WiFi Profile` พร้อมเติม SSID/Security
5. พิมพ์ password ผ่าน keyboard
6. กด `Save` เพื่อบันทึก NVM หรือ `Load/Clear` ตามต้องการ

## โครงข้อมูลที่บันทึก

1. SSID
2. Password
3. Security
4. Auto Connect
5. Header/CRC สำหรับตรวจความถูกต้องก่อน load

## จุดที่ใช้สอนใน EP06

1. การแยกหน้า UI ตามหน้าที่
2. การเชื่อม callback ข้ามหน้า
3. การใช้ `lv_keyboard` ในงานจริง
4. แนวคิด persistence บน NVM