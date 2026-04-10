# Using the Code Example (Project Specific)

เอกสารนี้สรุปวิธีใช้งานตัวอย่าง `ep02_button_event` แบบสั้น

## 1) Build

เปิด ModusToolbox shell แล้วรันในโฟลเดอร์โปรเจค:

```bash
make build
```

## 2) Program

```bash
make program
```

## 3) Runtime Check

1. แตะ `UP` ค่าเพิ่มทีละ 1
2. แตะ `DOWN` ค่าลดทีละ 1 (ไม่ติดลบ)
3. กดค้าง `UP/DOWN` ค่าเปลี่ยนเร็วขึ้นด้วย hold repeat
4. กด `RESET` แล้วค่ากลับ 0

## 4) Serial Check

หากเปิด `COUNTER_LOG_ENABLE (1)` ใน `counter_logic.c` ให้ตรวจ log:

1. `[COUNTER] INIT ...`
2. `[COUNTER] TAP ...`
3. `[COUNTER] HOLD_REPEAT ...`
4. `[COUNTER] RESET ...`

## 5) เอกสารหลัก

อ่านเวิร์กช็อปหลักที่ `../README.md`
