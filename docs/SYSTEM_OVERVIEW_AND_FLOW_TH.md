# System Overview & Project Flow (TH)

เอกสารนี้สรุประบบของ `ep05_wifi_list` ในภาพรวม เพื่อใช้ประกอบการสอนและการรีวิวโค้ด

## 1) System Overview

```mermaid
graph LR
    MAIN[main.c] --> UI[ui_wifi_list_create]
    UI --> NAV[Navigation Shell]
    NAV --> WIFI_PAGE[ui_wifi_list_page_create]

    WIFI_PAGE --> SCAN_BTN[Scan WiFi Button]
    WIFI_PAGE --> TIMER[Poll Timer]
    SCAN_BTN --> SERVICE[wifi_scan_service_start]
    TIMER --> SERVICE[wifi_scan_service_process]
    SERVICE --> CALLBACK[WCM Scan Callback]
    CALLBACK --> AP_LIST[AP Array + Sort RSSI]
    AP_LIST --> WIFI_PAGE
```

## 2) Runtime Flow

```mermaid
flowchart TD
    A[เข้า WiFi Page] --> B[Status Idle]
    B --> C[กด Scan WiFi]
    C --> D[เริ่ม cy_wcm_start_scan]
    D --> E[Status Scanning]
    E --> F[Timer Poll ทุก 150ms]
    F --> G{scan เสร็จหรือยัง}
    G -- ยัง --> F
    G -- เสร็จ --> H[อัปเดต AP List + Count]
    H --> I[ผู้ใช้กด AP Row]
    I --> J[แสดง Selected AP Detail]
```

## 3) จุดเน้นสำหรับการสอน

1. การแยก UI ออกจาก service ช่วยให้โค้ดอ่านง่ายและต่อยอดง่าย
2. ตัวอย่าง async flow แบบใช้งานจริง: callback + polling timer
3. หน้า EP05 โฟกัส scan list เท่านั้น เพื่อลดความซับซ้อนของ Level 1
4. การเชื่อมต่อและการบันทึกโปรไฟล์ให้ไปทำใน EP ถัดไป
