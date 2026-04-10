# EP01 System Overview & Project Flow

เอกสารนี้สรุปภาพรวมระบบและลำดับการทำงานของ `EP01 - Basic Label` เพื่อให้เห็นโครงสร้างโปรเจคก่อนต่อยอดใน EP ถัดไป

## 1) ภาพรวมองค์ประกอบระบบ

```mermaid
graph LR
    BOOT[System Boot] --> MAIN[proj_cm55/main.c]
    MAIN --> UI[ui_ep01_basic_label_create]
    UI --> IMG[app_logo.c / APP_LOGO]
    UI --> WIDGETS[Label + Image Widgets]
    WIDGETS --> DISP[4.3 inch Display]
```

คำอธิบายย่อ:

1. ระบบเริ่มจาก `main.c` แล้วเรียก UI ของ EP01
2. UI โหลดรูปจาก `APP_LOGO` และสร้างข้อความบนจอ
3. วัตถุ LVGL ถูกวาดออกบนจอแสดงผล

## 2) ลำดับการทำงานตั้งแต่บูตจนเห็นหน้า EP01

```mermaid
flowchart TD
    A[Boot System] --> B[Init Board + Display]
    B --> C[Init LVGL Runtime]
    C --> D[Call ui_ep01_basic_label_create]
    D --> E[Create logo + title + subtitle]
    E --> F[Render on screen]
```

คำอธิบายย่อ:

1. หลัง init ระบบและจอ จะเข้า runtime ของ LVGL
2. ฟังก์ชัน UI ของ EP01 ถูกเรียกเพียงจุดเดียว
3. เมื่อสร้าง object ครบ จะเห็นหน้าจอผลลัพธ์ทันที

## 3) การไหลของไฟล์ใน EP01

```mermaid
graph TD
    M[proj_cm55/main.c] --> U[proj_cm55/app_ui/ui_ep01_basic_label.c]
    U --> H[proj_cm55/app_ui/ui_ep01_basic_label.h]
    U --> L[proj_cm55/app_ui/app_logo.h]
    L --> C[proj_cm55/app_ui/app_logo.c]
```

คำอธิบายย่อ:

1. `main.c` เป็น entrypoint ฝั่ง CM55 ของ EP นี้
2. โค้ดหน้าจออยู่ใน `ui_ep01_basic_label.c`
3. โลโก้ถูกประกาศใน `app_logo.h` และเก็บข้อมูลจริงใน `app_logo.c`

## 4) โครงจัดวางหน้าจอของ EP01

```mermaid
flowchart TB
    TOP[Logo Zone] --> MID[Title Zone]
    MID --> BOT[Subtitle Zone]
```

คำอธิบายย่อ:

1. วางโลโก้ด้านบน
2. วาง title ใต้โลโก้
3. วาง subtitle ใต้ title เพื่อลดโอกาสข้อความทับรูป
