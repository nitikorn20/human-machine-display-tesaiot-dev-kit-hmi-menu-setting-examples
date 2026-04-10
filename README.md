# EP01 - Basic Label (HMI Menu & Setting)

เอกสารนี้เป็นเวิร์กช็อประดับเริ่มต้น (Level 1) สำหรับสอนการสร้างหน้าจอพื้นฐานด้วย LVGL บน TESAIoT Dev Kit (CM55)

## ข้อมูล Workshop

- EP: `EP01 - Basic Label`
- ระดับ: `Level 1`
- เวลาเรียนวิดีโอแนะนำ: `<= 5 นาที`
- ผลลัพธ์ที่คาดหวัง: แสดง `logo + title + subtitle` บนหน้าจอโดยจัด layout ไม่ให้ข้อความทับภาพ

## เป้าหมายการเรียนรู้

เมื่อจบ EP นี้ ผู้เรียนจะสามารถ:

1. เข้าใจโครงสร้างการเรียก UI ของ EP บน CM55
2. แก้ไขข้อความ สี และตำแหน่งของ LVGL widget พื้นฐาน
3. ปรับ layout ให้ `image` และ `label` ไม่ทับกัน

## โครงงานและไฟล์ที่ใช้

- โปรเจค: `ep01_basic_label`
- ไฟล์หลักที่ใช้ใน EP นี้:
1. `proj_cm55/app_ui/ui_ep01_basic_label.c`
2. `proj_cm55/app_ui/app_logo.c`
3. `proj_cm55/app_ui/app_logo.h`
4. `proj_cm55/main.c` (จุดเรียก UI)

## สิ่งที่ต้องเตรียม

1. ModusToolbox v3.7+ (เปิด terminal ที่รัน `make` ได้)
2. บอร์ด KIT_PSE84_AI + จอ 4.3 นิ้ว + สาย USB
3. เปิดโปรเจค `ep01_basic_label` ได้แล้ว

## ขั้นตอน Workshop

### Step 1: ตรวจว่าโปรเจคเรียก UI ของ EP01

- ทำอะไร: ตรวจว่าใน `main.c` เรียก `ui_ep01_basic_label_create()`
- ทำที่ไหน: `proj_cm55/main.c`
- ผลที่ควรได้: โปรแกรมบูตแล้วเข้าหน้า EP01 โดยตรง

### Step 2: จัดวางหน้าจอ (Logo + Label)

- ทำอะไร: ปรับตำแหน่ง logo, title, subtitle ใน `ui_ep01_basic_label_create()`
- ทำที่ไหน: `proj_cm55/app_ui/ui_ep01_basic_label.c`
- จุดสำคัญที่ควรอธิบายในวิดีโอ:
1. พื้นหลังหน้าจอ (`lv_obj_set_style_bg_color`)
2. วาง logo ด้านบน (`lv_obj_align(..., LV_ALIGN_TOP_MID, ...)`)
3. วาง title/subtitle ใต้ logo (`lv_obj_align_to`)
- ผลที่ควรได้: ตัวหนังสือไม่ทับกับรูป

### Step 3: Build และ Flash

```bash
make build
```

- ทำอะไร: build โปรเจคทั้งชุด และ flash ลงบอร์ดด้วยวิธีที่ใช้ในคลาส
- ผลที่ควรได้: build ผ่านครบ `proj_cm33_s`, `proj_cm33_ns`, `proj_cm55`

### Step 4: ตรวจผลลัพธ์

Checklist:

1. หน้าจอแสดง Logo + `EP01 - Basic Label` + `HMI Menu & Setting`
2. ไม่มีข้อความทับภาพ
3. UART แสดง banner: `HMI Menu & Setting: EP01 Basic Label`

## จุดที่ปรับแต่งได้ทันที

1. เปลี่ยนข้อความ `title/subtitle`
2. เปลี่ยนสีพื้นหลังและสีตัวอักษร
3. ปรับ offset ของ layout (`24`, `48`, `24`)
4. เปลี่ยนโลโก้ผ่าน image converter แล้วแทนที่ `app_logo.c`

## การเปลี่ยนฟอนต์ (สำคัญ)

หากต้องการเปลี่ยนขนาดฟอนต์ เช่นใช้ 30 px ให้ทำครบทั้ง 2 จุด:

1. เปิดใช้งานฟอนต์ใน `proj_cm55/lvgl_cfg/lv_conf.h`

```c
#define LV_FONT_MONTSERRAT_30 1
```

2. เรียกใช้งานฟอนต์ในโค้ด UI ด้วยตัวแปรฟอนต์จริง

```c
lv_obj_set_style_text_font(title, &lv_font_montserrat_30, LV_PART_MAIN);
```

ข้อควรจำ:

1. `LV_FONT_MONTSERRAT_30` ใช้สำหรับเปิด/ปิดฟอนต์ใน `lv_conf.h`
2. `lv_font_montserrat_30` ใช้ในโค้ดตอน set font ให้ label
3. ถ้าเปิดฟอนต์ใน `lv_conf.h` แล้ว แต่ยังใช้ตัวแปรผิด (`&LV_FONT_MONTSERRAT_30`) จะ build ไม่ผ่าน

## ปัญหาที่พบบ่อย

1. ภาพพื้นหลังไม่โปร่งใส: ตรวจว่าตอน convert ไม่ใช้ `RGB565` (ให้ใช้ `ARGB8888` หรือ `RGB565A8`)
2. ข้อความทับภาพ: ปรับตำแหน่งด้วย `lv_obj_align_to()`
3. Build ไม่ผ่านหลังเปลี่ยนโลโก้: ตรวจชื่อ symbol ใน `app_logo.c` ให้ตรง `APP_LOGO`
4. Build ไม่ผ่านหลังเปลี่ยนฟอนต์: ตรวจว่าเปิดฟอนต์ใน `lv_conf.h` และเรียก `&lv_font_montserrat_xx` ถูกต้อง

ดูรายละเอียดเพิ่มที่ `docs/TROUBLESHOOTING_TH.md`

## เอกสารแยก (อ่านต่อเมื่อจะต่อยอด)

1. [ภาพรวมระบบและลำดับการทำงาน](docs/SYSTEM_OVERVIEW_AND_FLOW_TH.md)
2. [Troubleshooting](docs/TROUBLESHOOTING_TH.md)
3. [References](docs/REFERENCES_TH.md)

## สรุป EP

EP01 เน้นการเริ่มต้น HMI ด้วย widget พื้นฐาน (`image`, `label`) และการจัด layout ที่อ่านง่ายบนจอจริง เพื่อใช้เป็นฐานสำหรับ EP ถัดไปในหมวด Setting
