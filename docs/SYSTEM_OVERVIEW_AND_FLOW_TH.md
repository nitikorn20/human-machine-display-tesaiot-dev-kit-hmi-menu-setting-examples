# System Overview & Project Flow (TH)

เอกสารนี้สรุปภาพรวมระบบและลำดับการทำงานของตัวอย่าง `Text Input Keyboard`

## 1) ภาพรวมองค์ประกอบ

```mermaid
graph LR
    MAIN[main.c] --> UI[ui_text_input_keyboard_create]
    UI --> A[Input A]
    UI --> B[Input B]
    UI --> D[Mode Dropdown]
    UI --> K[Keyboard]
    UI --> LR[Realtime Label]
    UI --> LC[Confirmed Label]
    UI --> LAYOUT[ui_text_input_layout.h]

    A --> LOGIC[text_input_logic.c]
    B --> LOGIC
    D --> LOGIC
    K --> LOGIC

    LOGIC --> LR
    LOGIC --> LC
    LOGIC --> UART[Serial Log]
```

สรุปสั้น:

1. `ui_text_input_keyboard.c` สร้างหน้าและผูก callback
2. `ui_text_input_layout.h` เก็บค่าตำแหน่ง/ขนาด
3. `text_input_logic.c` จัดการ event flow ทั้งหมด

## 2) Event Flow (ตามโค้ดปัจจุบัน)

```mermaid
flowchart TD
    A1[Tap Input A/B] --> A2[LV_EVENT_CLICKED or FOCUSED]
    A2 --> A3[Set active_textarea]
    A3 --> A4[Bind keyboard -> target input]
    A4 --> A5[Show keyboard]

    B1[Type in Input A] --> B2[LV_EVENT_VALUE_CHANGED]
    B2 --> B3[Update Realtime Label]

    C1[Press OK on keyboard] --> C2[LV_EVENT_READY]
    C2 --> C3{active_textarea}
    C3 -->|Input A| C4[Update Realtime Label]
    C3 -->|Input B| C5[Update Confirmed Label]
    C4 --> C6[Hide keyboard]
    C5 --> C6

    D1[Press Cancel] --> D2[LV_EVENT_CANCEL]
    D2 --> D3[Hide keyboard]

    E1[Change dropdown] --> E2[LV_EVENT_VALUE_CHANGED]
    E2 --> E3[Apply mode to both inputs]
    E3 --> E4[No keyboard popup from dropdown]
```

## 3) กติกาโหมดคีย์บอร์ด

1. `Normal`:
- `LV_KEYBOARD_MODE_TEXT_LOWER`
- รับอักขระทั่วไป

2. `Number`:
- `LV_KEYBOARD_MODE_NUMBER`
- จำกัด `accepted chars` เป็น `0123456789`

## 4) หมายเหตุด้านหน้าจอ

1. หน้า UI ปิดการ scroll ที่ `screen` โดยตรง
2. Keyboard ถูกสร้างไว้แต่ `hidden` ตอนเริ่มต้น
3. Keyboard จะเปิดจากการแตะ input เท่านั้น
