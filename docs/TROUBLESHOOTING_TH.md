# EP01 Troubleshooting (TH)

## กรณีที่ 1: โลโก้มีพื้นหลังทึบ (ไม่โปร่งใส)

- อาการ: ภาพโลโก้มีพื้นดำหรือพื้นทึบติดมาด้วย
- สาเหตุที่เป็นไปได้:
1. ตอนแปลงภาพเลือก color format เป็น `RGB565`
2. ไฟล์ต้นฉบับ PNG ไม่มี alpha จริง
- วิธีแก้:
1. แปลงใหม่ด้วย `ARGB8888` หรือ `RGB565A8`
2. ตรวจไฟล์ต้นฉบับว่าโปร่งใสจริงก่อน convert
- วิธีตรวจว่าหายแล้ว: โลโก้กลืนกับสีพื้นหลังจอ ไม่มีกรอบทึบ

## กรณีที่ 2: label ทับกับรูป

- อาการ: `EP01 - Basic Label` อยู่บนรูปโลโก้
- สาเหตุที่เป็นไปได้:
1. ใช้ `lv_obj_align` กับตำแหน่งใกล้กันเกินไป
2. ขนาดโลโก้เปลี่ยน แต่ offset เดิมไม่พอ
- วิธีแก้:
1. ย้ายโลโก้ไป `LV_ALIGN_TOP_MID`
2. ใช้ `lv_obj_align_to(title, logo, LV_ALIGN_OUT_BOTTOM_MID, ...)`
3. ปรับ offset ตามขนาดรูปจริง
- วิธีตรวจว่าหายแล้ว: title/subtitle อยู่ใต้โลโก้ชัดเจน

## กรณีที่ 3: build fail หลังแทนไฟล์โลโก้

- อาการ: compile error ที่ตัวแปรรูปภาพ
- สาเหตุที่เป็นไปได้:
1. symbol จาก converter มีช่องว่าง เช่น `Untitled design`
2. ชื่อใน `app_logo.c` ไม่ตรง `app_logo.h`
- วิธีแก้:
1. เปลี่ยนชื่อ symbol เป็น `APP_LOGO` และ `APP_LOGO_map`
2. ตรวจ `extern const lv_image_dsc_t APP_LOGO;` ใน `app_logo.h`
- วิธีตรวจว่าหายแล้ว: `make build` ผ่านใน `proj_cm55`

## กรณีที่ 4: build fail หลังเปลี่ยนฟอนต์

- อาการ: compile error ตอน set font ให้ label หรือหา symbol ฟอนต์ไม่เจอ
- สาเหตุที่เป็นไปได้:
1. เปิดฟอนต์ใน `lv_conf.h` แล้ว แต่เรียกใช้ผิดเป็น `&LV_FONT_MONTSERRAT_30`
2. ใช้ `&lv_font_montserrat_30` ใน UI แต่ลืมเปิด `#define LV_FONT_MONTSERRAT_30 1`
- วิธีแก้:
1. ใน `proj_cm55/lvgl_cfg/lv_conf.h` ให้เปิดฟอนต์ที่ต้องใช้ เช่น
   `#define LV_FONT_MONTSERRAT_30 1`
2. ในไฟล์ UI ให้เรียกตัวแปรฟอนต์จริง เช่น
   `&lv_font_montserrat_30`
3. Build ใหม่
- วิธีตรวจว่าหายแล้ว: build ผ่าน และขนาดฟอนต์บนจอเปลี่ยนตามที่ตั้ง
