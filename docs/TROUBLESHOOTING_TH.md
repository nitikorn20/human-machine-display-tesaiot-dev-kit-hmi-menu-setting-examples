# Troubleshooting (TH)

## กรณีที่ 1: กดแล้วไม่เปลี่ยนหน้า

สาเหตุที่เป็นไปได้:
1. ไม่ได้ bind `LV_EVENT_CLICKED`
2. callback ได้ `user_data` เป็น `NULL`
3. มี object อื่นทับ touch area

วิธีแก้:
1. ตรวจ `lv_obj_add_event_cb(..., LV_EVENT_CLICKED, &state)`
2. ตรวจ `lv_event_get_user_data(e)`
3. ปิด click ของ object ที่ไม่ต้องรับสัมผัส เช่น logo

## กรณีที่ 2: Sidebar ไม่เปิด/ไม่ปิด

สาเหตุที่เป็นไปได้:
1. ปุ่ม `Settings` ไม่ได้ผูก event
2. state `sidebar_expanded` ไม่ถูกสลับ

วิธีแก้:
1. ตรวจ `menu_nav_logic_settings_btn_event_cb`
2. ตรวจ log `[MENU_NAV] SIDEBAR expanded/collapsed`

## กรณีที่ 3: Active highlight ไม่ตรงกับหน้าปัจจุบัน

สาเหตุที่เป็นไปได้:
1. ยังไม่เรียก `menu_nav_logic_bind_nav_widgets(...)`
2. page id ไม่ตรงกับปุ่มที่ bind

วิธีแก้:
1. bind ปุ่ม top tabs + sidebar links ให้ครบ
2. ตรวจ mapping `MENU_NAV_PAGE_*` ใน logic

## กรณีที่ 4: Sidebar มี scroll ทั้งที่รายการไม่เยอะ

สาเหตุที่เป็นไปได้:
1. มี object ใน sidebar สูงเกินพื้นที่ที่เหลือ
2. ตั้งขนาดแบบเต็มสูง (`LV_PCT(100)`) ซ้อนกับ `flex_grow` หลายชั้น

วิธีแก้:
1. ให้รายการเมนูใน sidebar ใช้ content-height ตามจริง
2. ถ้าต้องมีบล็อกเพิ่ม ให้กำหนดความสูงแบบคงที่หรือ content-height
3. หลีกเลี่ยงการยืดเต็มสูงซ้อนหลายชั้นใน sidebar

## กรณีที่ 5: Footer จัดตำแหน่งไม่ตรง (ข้อความ/โลโก้)

สาเหตุที่เป็นไปได้:
1. footer ยังใช้ `START` align
2. padding ขวาเยอะเกิน
3. logo ต้องชดเชยพื้นหลังภาพเล็กน้อย

วิธีแก้:
1. ใช้ `LV_FLEX_ALIGN_SPACE_BETWEEN`
2. แยก `pad_left` และ `pad_right`
3. ปรับ `UI_MENU_FOOTER_LOGO_NUDGE_X` ใน `ui_menu_layout.h`

## กรณีที่ 6: ยังเห็น scrollbar ที่ไม่ต้องการ

สาเหตุที่เป็นไปได้:
1. object ล้น container
2. ลืมปิด scroll ที่ screen/content/menu

วิธีแก้:
1. ตรวจบรรทัด `lv_obj_clear_flag(..., LV_OBJ_FLAG_SCROLLABLE)`
2. ตรวจ `lv_obj_set_scrollbar_mode(..., LV_SCROLLBAR_MODE_OFF)`
3. ตรวจขนาด object ที่เพิ่งเพิ่มใหม่

## กรณีที่ 7: ไม่เห็น log ใน Serial Monitor

สาเหตุที่เป็นไปได้:
1. ปิด `MENU_NAV_LOG_ENABLE`
2. เปิด serial ผิดพอร์ต

วิธีแก้:
1. ตั้ง `#define MENU_NAV_LOG_ENABLE (1)`
2. ตรวจพอร์ต/baud ให้ถูกต้อง

## กรณีที่ 8: เปิด/ปิด Sidebar แล้วกด Top Tabs แล้วค้าง

สาเหตุที่เป็นไปได้:
1. ลอจิก detach sidebar ออกจาก `lv_menu` แบบทันที
2. เปลี่ยน page ทันทีในจังหวะที่เมนูยัง transition

วิธีแก้:
1. คง sidebar page ไว้ แล้วใช้ hide/show container (`menu_nav_apply_sidebar_state`)
2. ใช้ deferred page switch ด้วย `lv_async_call` (`menu_nav_queue_page_switch`)
3. ทดสอบซ้ำตามลำดับ: เปิด sidebar -> ปิด sidebar -> กด top tab