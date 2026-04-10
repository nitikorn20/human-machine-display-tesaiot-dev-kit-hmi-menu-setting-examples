# Design and Implementation (Project Specific)

เอกสารนี้อธิบายการออกแบบของตัวอย่าง `ep03_text_input_keyboard` ตามโค้ดปัจจุบัน

## Design Goal

1. สอนการใช้งาน `TextArea + Keyboard` แบบใช้งานจริง
2. แยกพฤติกรรม `Realtime` และ `Confirmed` ให้เห็นชัด
3. สอนการเลือกโหมด keyboard ด้วย dropdown โดยไม่ทำให้ UX สับสน

## Implementation Summary

1. มี input 2 ตัว:
- `Input A`: update output ทันทีเมื่อพิมพ์
- `Input B`: update output เมื่อกด `OK` บน keyboard

2. Keyboard behavior:
- ซ่อนตอนเริ่มต้น
- เปิดเฉพาะเมื่อแตะ input
- ปิดเมื่อ `READY` หรือ `CANCEL`

3. Dropdown behavior:
- ใช้เลือกโหมด `Normal` / `Number`
- เปลี่ยน mode และ input filter ให้ทั้งสอง input
- ไม่เปิด keyboard โดยตรง

4. Scroll behavior:
- ปิด scroll และ scrollbar ที่ root screen เพื่อให้หน้าเต็มจอคงที่

## File Responsibility

1. `proj_cm55/app_ui/ui_text_input_layout.h`
- เก็บค่าตำแหน่งและขนาดทั้งหมดของหน้า

2. `proj_cm55/app_ui/ui_text_input_keyboard.c`
- สร้าง widget
- bind event callback

3. `proj_cm55/app_ui/text_input_logic.c`
- จัดการ event flow และ update label/log

4. `proj_cm55/app_ui/text_input_logic.h`
- ประกาศ state และ API logic

## Notes

1. โครงสร้างนี้เหมาะกับการสอน เพราะแยก `Layout / UI / Logic` ชัดเจน
2. ผู้เรียนสามารถปรับหน้าตาได้จาก `ui_text_input_layout.h` โดยไม่กระทบ logic
