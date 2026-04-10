# Using the Code Example (Project Specific)

## 1) Build

รันในโฟลเดอร์โปรเจค:

```bash
make build
```

## 2) Program

```bash
make program
```

## 3) Runtime Check

1. ตอนเปิดหน้า: ไม่มี scrollbar
2. แตะ `Input A` แล้ว keyboard เปิด
3. พิมพ์ใน `Input A` แล้ว `Realtime Label` เปลี่ยนทันที
4. แตะ `Input B` แล้วพิมพ์ จากนั้นกด `OK` แล้ว `Confirmed Label` เปลี่ยน
5. กด `Cancel` แล้ว keyboard หาย โดยไม่ยืนยันค่าของ Input B
6. เปลี่ยน dropdown เป็น `Number` แล้วรับเฉพาะตัวเลข

## 4) Serial Check

เมื่อเปิด `TEXT_INPUT_LOG_ENABLE (1)` ให้ตรวจ log:

1. `[TEXT_INPUT] INIT ...`
2. `[TEXT_INPUT] MODE_NORMAL ...` / `MODE_NUMBER ...`
3. `[TEXT_INPUT] KB_SHOW ...` / `KB_HIDE ...`
4. `[TEXT_INPUT] REALTIME ...`
5. `[TEXT_INPUT] CONFIRM ...`
6. `[TEXT_INPUT] CANCEL ...`

## 5) จุดที่ผู้เรียนควรลองปรับเอง

1. ปรับ layout ใน `proj_cm55/app_ui/ui_text_input_layout.h`
2. ปรับข้อความบนจอใน `proj_cm55/app_ui/ui_text_input_keyboard.c`
3. ปรับเงื่อนไข event ใน `proj_cm55/app_ui/text_input_logic.c`

## 6) เอกสารหลัก

อ่าน workshop หลักที่ `../README.md`
