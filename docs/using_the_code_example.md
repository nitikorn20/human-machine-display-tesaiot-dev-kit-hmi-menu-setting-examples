# Using the Code Example (Project Specific)

## 1) Build

```bash
make build
```

## 2) Program

```bash
make program
```

## 3) Runtime Check

1. หน้าจอเริ่มที่ `Home`
2. Top Tabs (`Home/WiFi/Display/Info`) เปลี่ยนหน้าได้ครบ
3. ปุ่ม `Back` กลับหน้า `Home`
4. ปุ่ม `Settings` เปิด/ปิด sidebar ได้
5. เมนูใน sidebar เปลี่ยนหน้าได้ครบ
6. active highlight ตรงกับหน้าปัจจุบัน (ทั้ง top tab และ sidebar)
7. Footer: status ซ้าย, logo ขวา

## 4) Serial Check

ตั้งใน `menu_nav_logic.c`:

```c
#define MENU_NAV_LOG_ENABLE (1)
```

ข้อความที่ควรเห็น:

1. `[MENU_NAV] INIT ...`
2. `[MENU_NAV] PAGE -> ...`
3. `[MENU_NAV] SIDEBAR expanded/collapsed`
4. `[MENU_NAV] BACK -> Home`

หมายเหตุ: debug log เชิงวิเคราะห์ (`[TOUCH]`, `[STATE]`, `[CB]`) ถูกปิดแล้วในเวอร์ชันนี้

## 5) จุดที่ผู้เรียนควรลองปรับเอง

1. เปลี่ยนสี/spacing ใน `ui_menu_layout.h`
2. เพิ่ม page ใหม่ 1 หน้า แล้วผูก callback ตาม pattern เดิม
3. ปรับข้อความ status ให้สื่อสถานะระบบจริง
4. ปรับสเกลและตำแหน่ง logo ใน footer

## 6) เอกสารหลัก

อ่าน workflow หลักที่ `../README.md`