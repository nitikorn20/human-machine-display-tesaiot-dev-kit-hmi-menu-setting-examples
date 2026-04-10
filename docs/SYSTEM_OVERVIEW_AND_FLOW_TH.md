# System Overview And Flow (TH)

เอกสารนี้สรุปภาพรวมระบบของ EP07 Final WiFi Manager

## ภาพรวมการทำงาน

```mermaid
flowchart LR
    A[Boot] --> B[Connection Service Init]
    B --> C[Home Page]
    C --> D{Auto Connect?}
    D -->|Yes| E[Queue Connect]
    D -->|No| F[Wait User Action]
    E --> G[Connected]
    G --> H[Gateway Ping Monitor]
    G --> I{Link Lost?}
    I -->|Yes| J[Reconnect Backoff]
    J --> E
```

## Flow หลัก

1. เริ่มที่หน้า Home
2. โหลด profile จาก NVM
3. ถ้าเปิด auto connect -> queue connect อัตโนมัติ
4. ผู้ใช้สั่ง connect/disconnect/retry ได้จาก Home
5. หน้า WiFi Scan ใช้สแกน AP และส่ง AP ที่เลือกไปหน้า Profile
6. หน้า WiFi Profile ใช้บันทึก/โหลด/ลบ profile

## Scan Guard Policy

1. บล็อกการ scan เฉพาะช่วง `Connecting`, `Reconnect Wait`, `Disconnecting`
2. อนุญาต scan เมื่อ `Connected` เพื่อให้เลือก AP ใหม่ได้

## จุดที่ใช้สอนใน EP07

1. แยก UI กับ runtime service ให้ชัดเจน
2. ใช้ command queue + worker task สำหรับ network action
3. reconnect policy แบบ backoff
4. health-check internet ด้วย gateway ping
5. ออกแบบ flow ให้ใช้งานจริงและยังอธิบายง่าย
