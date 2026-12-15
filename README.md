![KB_SOC](./Gemini_Generated_Image_sc4zsc4zsc4zsc4z.jpeg)

คลังความรู้ Edge AI SoC & ระบบตรวจสอบสะพาน (6 ไฟล์ .md | เน้นออกแบบ ไม่มีโค้ด)
│
├── 1. ชิปประมวลผล Edge AI & วิดีโอ
│   ├── Axera: สเปกและการใช้งาน (AX8850, AX650N, AX630C)
│   ├── ISP vs. VPU: ประมวลผลภาพกล้อง & เร่งความเร็ว H.264/H.265
│   └── Huawei Ascend: ระบบ DVPP, VDEC/VENC, VPC, AIPP (เทียบกับ Axera)
│
├── 2. พื้นฐานฮาร์ดแวร์ (MPSoC & FPGA)
│   ├── การทำงานร่วมกันของ CPU + FPGA Logic
│   ├── การส่งข้อมูลผ่าน AXI / DMA
│   └── แนวคิด Heterogeneous Computing
│
├── 3. การออกแบบระบบตรวจสอบสะพาน (Bridge Monitoring)
│   ├── ผสานข้อมูล: กล้อง CCTV + เซนเซอร์วัดแรงสั่นสะเทือน (ADXL355)
│   └── เป้าหมาย: เฝ้าระวังและคาดการณ์ความเสียหายโครงสร้างล่วงหน้า
│
└── 4. แนวทางติดตั้งใช้งานจริง (บนบอร์ด KV260)
    ├── ฝั่ง FPGA: รับข้อมูลและกรองสัญญาณแบบ Real-time
    └── ฝั่ง CPU: ทำ AI Fusion ➔ ตรวจจับความผิดปกติ ➔ แจ้งเตือนผ่าน MQTT

This is a Thai-language technical knowledge base, not a traditional software repository. It currently contains six Markdown documents covering edge AI SoCs and bridge-monitoring architecture.

Axera and edge video processors: AX8850, AX650N, and AX630C specifications and use cases.
ISP vs. VPU: How camera image processing and H.264/H.265 video acceleration work.
Huawei Ascend: DVPP, VDEC/VENC, VPC, and AIPP hardware pipelines compared with Axera.
MPSoC and FPGA: CPU, FPGA programmable logic, AXI/DMA, and heterogeneous computing concepts.
Bridge monitoring design: Combining CCTV and ADXL355 vibration sensing for predictive structural monitoring.
Implementation flow: A proposed KV260-based system where FPGA handles real-time acquisition/filtering and the CPU handles AI fusion, anomaly detection, and MQTT alerts.
The documents are conceptual and design-oriented, mixing architecture diagrams, component comparisons, hardware recommendations, and implementation guidance. There is no source code, build system, or executable project in the repository.
