# Troubleshooting (TH)

## กรณีที่ 1: แตะ Input แล้ว keyboard ไม่เปิด

- สาเหตุที่เป็นไปได้:
1. ไม่ได้ bind event `LV_EVENT_CLICKED` / `LV_EVENT_FOCUSED` กับ input
2. callback ได้ `state` เป็น `NULL`
- วิธีแก้:
1. ตรวจ `lv_obj_add_event_cb(input, ..., LV_EVENT_CLICKED, &state)`
2. ตรวจ `lv_event_get_user_data(e)` ไม่เป็น `NULL`

## กรณีที่ 2: เปลี่ยน Dropdown แล้ว keyboard เด้งขึ้นเอง

- สาเหตุที่เป็นไปได้:
1. ไปเพิ่ม `show keyboard` ใน `text_input_logic_mode_event_cb`
- วิธีแก้:
1. ใน mode callback ให้ทำเฉพาะ `text_input_apply_mode_for_all()`
2. ห้ามเรียก `text_input_show_keyboard()` จาก dropdown event

## กรณีที่ 3: พิมพ์ Input A แล้ว Realtime Label ไม่เปลี่ยน

- สาเหตุที่เป็นไปได้:
1. ไม่ได้ผูก `LV_EVENT_VALUE_CHANGED` กับ Input A
2. เงื่อนไข target ใน callback ไม่ตรง
- วิธีแก้:
1. ตรวจ event bind ของ Input A
2. ตรวจเงื่อนไข `target == state->realtime_textarea`

## กรณีที่ 4: กด OK แล้ว Confirmed Label ไม่เปลี่ยน

- สาเหตุที่เป็นไปได้:
1. active input ไม่ใช่ Input B ตอนกด OK
2. ไม่ได้ผูก `LV_EVENT_READY` ของ keyboard
- วิธีแก้:
1. แตะ Input B ก่อนพิมพ์
2. ตรวจ `LV_EVENT_READY` bind ใน UI file

## กรณีที่ 5: โหมด Number ยังพิมพ์ตัวอักษรได้

- สาเหตุที่เป็นไปได้:
1. ตั้ง keyboard mode แต่ไม่ได้ตั้ง accepted chars
- วิธีแก้:
1. ตรวจ `lv_keyboard_set_mode(..., LV_KEYBOARD_MODE_NUMBER)`
2. ตรวจ `lv_textarea_set_accepted_chars(..., "0123456789")`

## กรณีที่ 6: ยังเห็น scrollbar บนหน้า

- สาเหตุที่เป็นไปได้:
1. ลืมปิด scroll ที่ root screen
2. มี object ล้นขอบจอ
- วิธีแก้:
1. ตรวจว่ามีสองบรรทัดนี้ใน UI:
   - `lv_obj_clear_flag(screen, LV_OBJ_FLAG_SCROLLABLE);`
   - `lv_obj_set_scrollbar_mode(screen, LV_SCROLLBAR_MODE_OFF);`
2. ลดขนาดหรือขยับวัตถุที่ล้น (เช่น logo, keyboard)

## กรณีที่ 7: ไม่เห็น log ใน Serial Monitor

- สาเหตุที่เป็นไปได้:
1. ปิด `TEXT_INPUT_LOG_ENABLE`
2. เปิด serial ผิดพอร์ต
- วิธีแก้:
1. ตั้ง `#define TEXT_INPUT_LOG_ENABLE (1)`
2. ตรวจพอร์ต/baud ให้ตรง
