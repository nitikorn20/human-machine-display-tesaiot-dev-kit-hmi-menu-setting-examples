# Button Event Counter (HMI Menu & Setting)

เอกสารนี้เป็นเวิร์กช็อประดับเริ่มต้น (Level 1) สำหรับสอนการใช้งาน `button event` บน LVGL ผ่านตัวอย่างตัวนับ `Count Up / Count Down / Reset`

## ข้อมูล Workshop

- หัวข้อ: `Button Event Counter`
- ระดับ: `Level 1`
- เวลาเรียนวิดีโอแนะนำ: `<= 5 นาที`
- ผลลัพธ์ที่คาดหวัง: แตะครั้งเดียวเปลี่ยนค่า 1 step และกดค้างแล้ววิ่งเร็วขึ้น

## เป้าหมายการเรียนรู้

เมื่อจบหัวข้อนี้ ผู้เรียนจะสามารถ:

1. ผูก callback กับปุ่มใน LVGL ได้
2. รับค่า `user_data` จากปุ่มเพื่อใช้ callback เดียวกันได้
3. แยกโครงไฟล์ `UI` และ `Logic` เพื่อให้แก้ง่าย
4. ทำปุ่มกดค้างแบบง่ายด้วย `LV_EVENT_LONG_PRESSED_REPEAT`

## โครงงานและไฟล์ที่ใช้

- โปรเจค: `ep02_button_event`
- ไฟล์หลัก:
1. `proj_cm55/app_ui/ui_button_counter.c`
2. `proj_cm55/app_ui/counter_logic.c`
3. `proj_cm55/app_ui/counter_logic.h`
4. `proj_cm55/main.c`

## ขั้นตอน Workshop

### Step 1: ตรวจ entrypoint ของหน้า UI

- ตรวจใน `proj_cm55/main.c` ว่าเรียก `ui_button_counter_create()`

### Step 2: ผูก event ของปุ่มแบบไม่ซับซ้อน

- ทำใน `proj_cm55/app_ui/ui_button_counter.c`
- แนวทาง:
1. `LV_EVENT_PRESSED` สำหรับแตะครั้งเดียว
2. `LV_EVENT_LONG_PRESSED_REPEAT` สำหรับกดค้าง
3. `RESET` ใช้ `LV_EVENT_PRESSED`

### Step 3: จัด logic การนับใน callback เดียว

- ทำใน `proj_cm55/app_ui/counter_logic.c`
- พฤติกรรม:
1. `PRESSED` ใช้ `tap_delta` (เช่น +1 / -1)
2. `LONG_PRESSED_REPEAT` ใช้ `hold_repeat_delta` (เช่น +5 / -5)

### Step 4: Build และ Flash

```bash
make build
```

### Step 5: ตรวจผลลัพธ์

1. แตะ `UP` = +1
2. แตะ `DOWN` = -1 (ไม่ติดลบ)
3. กดค้าง `UP` = เพิ่มเร็วขึ้นด้วย step +5
4. กดค้าง `DOWN` = ลดเร็วขึ้นด้วย step -5
5. กด `RESET` = กลับ 0

## ปรับแต่งเพิ่มได้เร็ว

ปรับใน `proj_cm55/app_ui/ui_button_counter.c`:

1. `s_up_action.hold_repeat_delta = 5;`
2. `s_down_action.hold_repeat_delta = -5;`

ถ้าต้องการเร็วขึ้นอีก ให้เปลี่ยนเป็น `10/-10`


## Serial Monitor Log (จุดสำคัญ)

ใน `proj_cm55/app_ui/counter_logic.c`:

1. `#define COUNTER_LOG_ENABLE (1)` เปิด log
2. เปลี่ยนเป็น `(0)` เพื่อปิด log

ข้อความที่ควรเห็นใน Serial:

1. `[COUNTER] INIT ...`
2. `[COUNTER] TAP ...`
3. `[COUNTER] HOLD_REPEAT ...`
4. `[COUNTER] RESET ...`

## ปัญหาที่พบบ่อย

1. แตะครั้งเดียวแล้วเหมือนนับซ้ำ: อย่าใช้ `LV_EVENT_PRESSING` ในเวอร์ชันง่าย
2. กดค้างไม่วิ่ง: ตรวจว่าผูก `LV_EVENT_LONG_PRESSED_REPEAT` แล้ว
3. ค่าติดลบ: ตรวจ logic clamp ใน `counter_logic_apply_delta()`

ดูรายละเอียดเพิ่มที่ `docs/TROUBLESHOOTING_TH.md`

## เอกสารแยก

1. [ภาพรวมระบบและลำดับการทำงาน](docs/SYSTEM_OVERVIEW_AND_FLOW_TH.md)
2. [Troubleshooting](docs/TROUBLESHOOTING_TH.md)
3. [References](docs/REFERENCES_TH.md)

## สรุปหัวข้อ

ตัวอย่างนี้ใช้วิธีที่ง่ายที่สุดเพื่อให้ UX ใช้งานจริงได้: แตะ 1 ครั้งนับ 1 step และกดค้างด้วย `LONG_PRESSED_REPEAT` เพื่อวิ่งเร็วขึ้น



