# Design and Implementation (Project Specific)

เอกสารนี้อธิบายเฉพาะการออกแบบของตัวอย่าง `ep02_button_event`

## Design Goal

1. ผู้เรียนแตะปุ่มแล้วเห็นผลทันที
2. ผู้เรียนกดค้างเพื่อปรับค่าเร็วขึ้นได้
3. โค้ดอ่านง่าย แยก UI และ Logic ชัดเจน

## Implementation Summary

1. `ui_button_counter_create()` สร้าง layout และปุ่มทั้งหมด
2. ปุ่ม `UP/DOWN` ผูก 2 event:
- `LV_EVENT_PRESSED` สำหรับ tap
- `LV_EVENT_LONG_PRESSED_REPEAT` สำหรับ hold
3. `counter_logic_button_event_cb()` เลือกใช้ `tap_delta` หรือ `hold_repeat_delta`
4. `counter_logic_apply_delta()` จัดการ clamp ไม่ให้ค่าติดลบ
5. `counter_logic_reset_event_cb()` รีเซ็ตค่าเป็นศูนย์

## Serial Logging

1. ใช้ `COUNTER_LOG_ENABLE` ควบคุมการพิมพ์ log
2. log หลัก: `INIT`, `TAP`, `HOLD_REPEAT`, `RESET`
3. ใช้สำหรับสอน flow และ debug runtime

## Notes

1. เอกสารหลักสำหรับผู้เรียนอยู่ที่ `../README.md`
2. เอกสารเสริมอยู่ในโฟลเดอร์ `docs/` ของโปรเจคนี้เท่านั้น
