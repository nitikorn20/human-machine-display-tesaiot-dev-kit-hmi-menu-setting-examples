# Troubleshooting (TH)

## กรณีที่ 1: แตะแล้วค่าไม่เปลี่ยน

- สาเหตุที่เป็นไปได้:
1. ไม่ได้ผูก `LV_EVENT_PRESSED`
2. callback ไม่ได้รับ `user_data`
- วิธีแก้:
1. ตรวจ `lv_obj_add_event_cb(..., LV_EVENT_PRESSED, &action)`
2. ตรวจว่า `action.state` ไม่เป็น `NULL`

## กรณีที่ 2: กดค้างแล้วไม่วิ่งเร็วขึ้น

- สาเหตุที่เป็นไปได้:
1. ไม่ได้ผูก `LV_EVENT_LONG_PRESSED_REPEAT`
2. `hold_repeat_delta` เป็น 0
- วิธีแก้:
1. เพิ่ม callback ของ `LV_EVENT_LONG_PRESSED_REPEAT`
2. ตั้ง `hold_repeat_delta` เป็นค่าที่ต้องการ เช่น `5` หรือ `10`

## กรณีที่ 3: แตะครั้งเดียวแล้วเหมือนเพิ่ม 2 ครั้ง

- สาเหตุที่เป็นไปได้:
1. ใช้ `LV_EVENT_PRESSING` ร่วมกับ `PRESSED`
2. logic repeat ซับซ้อนเกินจำเป็น
- วิธีแก้:
1. ใช้เฉพาะ `PRESSED` + `LONG_PRESSED_REPEAT`
2. ตัด event `PRESSING` ออกจากเวอร์ชันพื้นฐาน

## กรณีที่ 4: ค่าติดลบ

- สาเหตุที่เป็นไปได้:
1. ไม่มี clamp หลังลบค่า
- วิธีแก้:
1. เช็ก `if(value < 0) value = 0;` ใน `counter_logic_apply_delta()`

## กรณีที่ 5: Build fail หลังเปลี่ยนฟอนต์

- สาเหตุที่เป็นไปได้:
1. ไม่ได้เปิดฟอนต์ใน `lv_conf.h`
2. เรียกชื่อฟอนต์ไม่ถูก (`lv_font_montserrat_xx`)
- วิธีแก้:
1. เปิด `#define LV_FONT_MONTSERRAT_xx 1`
2. ใช้ `&lv_font_montserrat_xx` ในโค้ด

## กรณีที่ 6: ไม่เห็น log ใน Serial Monitor

- สาเหตุที่เป็นไปได้:
1. ปิด `COUNTER_LOG_ENABLE` ไว้
2. Serial monitor ยังไม่เชื่อมพอร์ตที่ถูกต้อง
- วิธีแก้:
1. ตรวจใน `counter_logic.c` ให้ `COUNTER_LOG_ENABLE` เป็น `(1)`
2. เช็คพอร์ตและ baud ของ serial monitor ให้ตรงกับบอร์ด
