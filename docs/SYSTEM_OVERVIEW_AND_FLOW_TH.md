# System Overview & Project Flow (TH)

เอกสารนี้สรุปภาพรวมระบบและลำดับการทำงานของตัวอย่าง `Button Event Counter` ให้ตรงกับโค้ดล่าสุด

## 1) ภาพรวมองค์ประกอบ

```mermaid
graph LR
    BOOT[System Boot] --> MAIN[proj_cm55/main.c]
    MAIN --> UI[ui_button_counter_create]
    UI --> BTN[UP / DOWN / RESET]
    BTN --> LOGIC[counter_logic_button_event_cb / counter_logic_reset_event_cb]
    LOGIC --> LABEL[Counter Value Label]
    LABEL --> DISP[4.3 inch Display]
    LOGIC --> UART[Serial Log]
```

สรุปสั้น:

1. `main.c` เรียกหน้า counter
2. ปุ่มส่ง event เข้า logic
3. logic อัปเดตค่า, รีเฟรช label และพิมพ์ log สำคัญลง serial

## 2) Event Flow (ตามโค้ดปัจจุบัน)

```mermaid
flowchart TD
    A[กดปุ่ม UP/DOWN] --> B{Event Code}
    B -->|LV_EVENT_PRESSED| C[ใช้ tap_delta]
    B -->|LV_EVENT_LONG_PRESSED_REPEAT| D[ใช้ hold_repeat_delta]
    C --> E[apply delta + clamp]
    D --> E
    E --> F[refresh label]
    F --> G[print log TAP/HOLD_REPEAT]

    R[กด RESET] --> R1[LV_EVENT_PRESSED]
    R1 --> R2[set value = 0]
    R2 --> R3[refresh label]
    R3 --> R4[print log RESET]
```

จุดสำคัญ:

1. แตะครั้งเดียวใช้ `LV_EVENT_PRESSED`
2. กดค้างใช้ `LV_EVENT_LONG_PRESSED_REPEAT`
3. กันค่าติดลบใน `counter_logic_apply_delta()`

## 3) โครงไฟล์หลัก

```mermaid
graph TD
    M[proj_cm55/main.c] --> U[proj_cm55/app_ui/ui_button_counter.c]
    U --> H[proj_cm55/app_ui/counter_logic.h]
    H --> C[proj_cm55/app_ui/counter_logic.c]
```

หน้าที่ไฟล์:

1. `main.c`: entrypoint และ LVGL loop
2. `ui_button_counter.c`: layout, style, binding event
3. `counter_logic.c`: state update, clamp, serial log

## 4) Layout หน้าจอ

```mermaid
flowchart TB
    L[Logo Top Right]
    T[Title + Subtitle]
    V[COUNT + Value]
    B[Button Row: UP | DOWN | RESET]
    L --> T --> V --> B
```

หมายเหตุ:

1. โลโก้ scale 0.5x (`lv_image_set_scale(..., 128)`)
2. ปุ่มแยกสีชัดเจนเพื่อสื่อบทบาทการใช้งาน
