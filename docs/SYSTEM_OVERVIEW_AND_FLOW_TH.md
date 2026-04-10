# System Overview & Project Flow (TH)

เอกสารนี้สรุปภาพรวมระบบของ `ep04_menu_navigation` ตามโค้ดปัจจุบัน

## 1) Architecture

```mermaid
graph LR
    MAIN[main.c] --> UI[ui_menu_navigation_create]
    UI --> LAYOUT[ui_menu_layout.h]
    UI --> MENU[lv_menu]

    MENU --> HOME[Home Page]
    MENU --> WIFI[WiFi Page]
    MENU --> DISP[Display Page]
    MENU --> DEV[Device Info Page]
    MENU --> SIDEBAR[Sidebar Page]

    UI --> LOGIC[menu_nav_logic.c]
    LOGIC --> ACTIVE[Active Highlight]
    LOGIC --> STATUS[Footer Status]
    LOGIC --> UART[Serial Log]
```

## 2) Navigation Flow

```mermaid
flowchart TD
    A[Start] --> B[Home Page]
    B --> C[Top Tab Click]
    B --> D[Sidebar Link Click]
    C --> E[Queue Page Switch]
    D --> E
    E --> F[Async Apply Page]
    F --> G[Update current_page]
    G --> H[Update active highlight]
    G --> I[Update footer status]

    J[Settings Click] --> K[Toggle sidebar hide/show]
    K --> I

    L[Back Click] --> M[Go Home]
    M --> E
```

## 3) Key Points for Teaching

1. หน้า content ทุกหน้าใช้ full-panel pattern เดียวกัน
2. sidebar แยกจาก content อย่างชัดเจน
3. style active ช่วยผู้เรียนเห็นสถานะหน้าได้ทันที
4. ใช้ deferred switch (`lv_async_call`) เพื่อเลี่ยงค้างหลัง toggle sidebar
5. โครงนี้พร้อมต่อยอดไป EP05+ โดยไม่ต้องรื้อ architecture