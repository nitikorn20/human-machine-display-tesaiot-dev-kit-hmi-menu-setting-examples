# References (TH)

## เอกสารอ้างอิงหลัก

1. LVGL Documentation: https://docs.lvgl.io/
2. LVGL Events: https://docs.lvgl.io/master/details/common-widget-features/events.html
3. LVGL `lv_event_code_t`: `LV_EVENT_PRESSED`, `LV_EVENT_LONG_PRESSED_REPEAT`

## ไฟล์อ้างอิงในโปรเจค

1. `proj_cm55/app_ui/ui_button_counter.c`
2. `proj_cm55/app_ui/counter_logic.c`
3. `proj_cm55/app_ui/counter_logic.h`
4. `proj_cm55/main.c`

## หมายเหตุการใช้งาน

1. ตัวอย่างนี้ใช้แนวทางง่าย: tap 1 step + hold repeat หลาย step
2. เปิด/ปิด serial log ได้ที่ `COUNTER_LOG_ENABLE` ใน `counter_logic.c`
3. เหมาะกับบทเรียน Level 1 ที่เน้นนำไปใช้ได้ทันที
