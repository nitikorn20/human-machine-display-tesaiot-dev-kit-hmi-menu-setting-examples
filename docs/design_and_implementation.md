# Design and Implementation (Project Specific)

เอกสารนี้สรุปการออกแบบของ `ep07_final_wifi_manager` ให้ตรงกับโค้ดปัจจุบัน

## Design Goal

1. ใช้ navigation แบบเรียบง่าย (Header + Top Tabs + Content + Footer)
2. แยกงานเครือข่ายเป็น service กลาง และให้ UI อ่านสถานะผ่าน snapshot
3. ใช้ NVM profile เป็นแหล่งข้อมูลเดียวสำหรับ connect/auto-connect
4. รองรับ reconnect อัตโนมัติและแสดง health ของ internet บน HMI

## Runtime Structure

1. Navigation Shell (`app_ui/nav`)
- สร้างโครงหน้าจอหลักและ route ไป `Home`, `WiFi Scan`, `WiFi Profile`
- ใช้ async page switch เพื่อลดความเสี่ยง freeze ตอนกดสลับหน้าเร็ว

2. WiFi Status Page (`app_ui/wifi_conn/ui_wifi_status_page.c`)
- แสดง state, SSID, IP, RSSI, reconnect status, last result
- ปุ่ม `Connect Saved`, `Disconnect`, `Retry`
- poll snapshot ทุกช่วงเวลาโดยไม่บล็อก UI
- startup auto-connect ทำครั้งเดียวหลังสร้างหน้าเสร็จ

3. WiFi Connection Service (`app_ui/wifi_conn/wifi_connection_service.c`)
- command queue + worker task เพื่อ serialize งาน connect/disconnect/retry
- ลงทะเบียน WCM callback แล้วส่ง event เข้า queue
- reconnect backoff: 1000 -> 2000 -> 5000 -> 10000 ms
- internet health-check ด้วย gateway ping (periodic + fail threshold)

4. WiFi Scan Page (`app_ui/wifi_list`)
- scan AP จริงด้วย WCM
- เลือก AP แล้วส่งค่าไปหน้า Profile
- มี scan guard กันงานชนในช่วง `Connecting`, `Reconnect Wait`, `Disconnecting`
- ขณะ `Connected` ยังอนุญาตให้ scan ได้

5. WiFi Profile Page (`app_ui/wifi_profile/ui_wifi_profile_page.c`)
- ฟอร์ม SSID/Password/Security/Auto Connect
- ใช้ LVGL keyboard สำหรับ text input
- Save/Load/Clear profile

6. Profile Store (`app_ui/wifi_profile/wifi_profile_store.c`)
- จัดเก็บ profile แบบ fixed record
- ตรวจ header + CRC ก่อน load
- skip write เมื่อข้อมูลเดิมซ้ำ เพื่อลด NVM wear

## Bug Prevention ที่ใส่ไว้

1. Queue-based command flow ลดโอกาสเรียก connect/disconnect ซ้อน
2. WCM callback ไม่แตะ LVGL UI โดยตรง
3. Async page switch ลด race ตอนเปลี่ยนหน้า
4. Scan guard ช่วยป้องกัน scan/connect ชนกัน
5. Home page อ่านสถานะผ่าน snapshot เดียวจาก service

## สิ่งที่ตัดออกเพื่อให้สอนง่าย

1. Sidebar และ flow ย่อ/ขยายเมนู
2. Debug log เชิงลึกที่ไม่จำเป็นกับผู้เรียนระดับต้น
3. โครงหลายชั้นที่ไม่จำเป็นต่อเป้าหมาย EP07
