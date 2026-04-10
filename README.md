# Text Input Keyboard (HMI Menu & Setting)

เอกสารนี้เป็นเวิร์กช็อประดับเริ่มต้น (Level 1) สำหรับสอน `TextArea + Keyboard + Event` บน LVGL

## ข้อมูล Workshop

- หัวข้อ: `Text Input Keyboard`
- ระดับ: `Level 1`
- เวลาเรียนวิดีโอแนะนำ: `<= 5 นาที`
- ผลลัพธ์ที่คาดหวัง:
1. มี output แบบ realtime จาก Input A
2. มี output แบบ confirm จาก Input B (อัปเดตเมื่อกด OK)
3. เลือกโหมด keyboard ได้ผ่าน dropdown (`Normal/Number`)
4. หน้าเริ่มต้นไม่แสดง scrollbar

## โครงงานและไฟล์ที่ใช้

- โปรเจค: `ep03_text_input_keyboard`
- ไฟล์หลัก:
1. `proj_cm55/app_ui/ui_text_input_keyboard.c` (สร้าง widget + bind event)
2. `proj_cm55/app_ui/ui_text_input_layout.h` (ค่าตำแหน่ง/ขนาด UI)
3. `proj_cm55/app_ui/text_input_logic.c` (logic ของ event)
4. `proj_cm55/app_ui/text_input_logic.h`
5. `proj_cm55/main.c`

## แนวทางจัดระเบียบไฟล์

1. `ui_text_input_layout.h`
- แก้ค่าหน้าตาอย่างเดียว: x/y, width/height, scale

2. `ui_text_input_keyboard.c`
- สร้าง widget และผูก callback
- มีคำสั่งปิด scroll ของหน้า

3. `text_input_logic.c`
- คุม behavior ทั้งหมดของ input, keyboard, dropdown

## ขั้นตอน Workshop

### Step 1: ตรวจ entrypoint

- ตรวจใน `proj_cm55/main.c` ว่าเรียก `ui_text_input_keyboard_create()`

### Step 2: ตรวจ layout และ widget

- ทำใน `proj_cm55/app_ui/ui_text_input_keyboard.c`
- ค่า layout อยู่ที่ `proj_cm55/app_ui/ui_text_input_layout.h`
- องค์ประกอบที่ต้องมี:
1. `Input A (Realtime)` + `Realtime Label`
2. `Input B (Confirmed on OK)` + `Confirmed Label`
3. `Keyboard Mode` dropdown
4. Keyboard ซ่อนตอนเริ่มต้น

### Step 3: ปิด scrollbar ของหน้า

```c
lv_obj_clear_flag(screen, LV_OBJ_FLAG_SCROLLABLE);
lv_obj_set_scrollbar_mode(screen, LV_SCROLLBAR_MODE_OFF);
```

### Step 4: ผูก event หลัก

1. Input A/B: `LV_EVENT_CLICKED` + `LV_EVENT_FOCUSED` เพื่อเปิด keyboard
2. Input A: `LV_EVENT_VALUE_CHANGED` เพื่ออัปเดต Realtime Label
3. Keyboard: `LV_EVENT_READY` / `LV_EVENT_CANCEL`
4. Dropdown: `LV_EVENT_VALUE_CHANGED` เพื่อเปลี่ยน mode เท่านั้น

### Step 5: Build และ Flash

```bash
make build
make program
```

### Step 6: ตรวจผลลัพธ์

1. ตอนเปิดหน้า: ไม่มี scrollbar
2. แตะ Input A: keyboard เปิด และพิมพ์แล้ว Realtime Label เปลี่ยนทันที
3. แตะ Input B: keyboard เปิด และ Confirmed Label เปลี่ยนเมื่อกด `OK`
4. กด `Cancel`: ไม่ยืนยันค่าใหม่ของ Confirmed Label
5. เปลี่ยนเป็น `Number`: รับเฉพาะ `0-9`

## Serial Monitor Log

ใน `proj_cm55/app_ui/text_input_logic.c`:

1. `#define TEXT_INPUT_LOG_ENABLE (1)` เปิด log
2. เปลี่ยนเป็น `(0)` เพื่อปิด log

ข้อความที่ควรเห็น:

1. `[TEXT_INPUT] INIT ...`
2. `[TEXT_INPUT] MODE_NORMAL ...` / `MODE_NUMBER ...`
3. `[TEXT_INPUT] KB_SHOW ...` / `KB_HIDE ...`
4. `[TEXT_INPUT] REALTIME ...`
5. `[TEXT_INPUT] CONFIRM ...`
6. `[TEXT_INPUT] CANCEL ...`

## เอกสารแยก

1. [ภาพรวมระบบและลำดับการทำงาน](docs/SYSTEM_OVERVIEW_AND_FLOW_TH.md)
2. [Troubleshooting](docs/TROUBLESHOOTING_TH.md)
3. [Design and Implementation](docs/design_and_implementation.md)
4. [Using the Code Example](docs/using_the_code_example.md)
5. [References](docs/REFERENCES_TH.md)
