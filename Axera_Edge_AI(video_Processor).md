# Axera คือใคร

Axera เป็นบริษัทชิป AI จากจีน ก่อตั้งปี 2019 ที่เซี่ยงไฮ้ โฟกัสที่ **Edge Vision AI** โดยเฉพาะ ไม่ได้ทำ FPGA ไม่ได้ทำ GPU ทั่วไป

ตัวเรือธงตอนนี้คือ **AX650N**

- สเปกจากเว็บ Axera เอง: เป็น SoC ที่รวม **Octa-core Cortex-A55 + NPU 43.2 TOPS @ INT4 หรือ 10.8 TOPS @ INT8 + ISP รองรับ 8K@30fps + VPU H.264/H.265**
- ส่วนรุ่นย่อย **AX650N/C** ที่ใช้ในบอร์ด Sipeed บางรุ่น จะเคลมสูงกว่านั้นคือ **72 TOPS @ INT4 / 18 TOPS @ INT8** ต้องเช็ครุ่นย่อยให้ดีก่อนซื้อ เพราะตัวเลข TOPS ของ Axera มีหลายเวอร์ชันมาก

Axera (Axera Technology / 爱芯元智) เป็นผู้ผลิตชิป AI Inference SoC ระดับแนวหน้าของโลก โดยมีความเชี่ยวชาญพิเศษในด้านชิปประมวลผลภาพอัจฉริยะ (Intelligent Vision) ที่โดดเด่นเรื่อง AI-ISP (ประมวลผลภาพในสภาพแสงน้อย) และประสิทธิภาพ NPU ที่คุ้มค่าพลังงาน

ต่อไปนี้คือตัวอย่าง **SOC รุ่นเรือธงและรุ่นหลัก 3 รุ่น** ของ Axera พร้อมรายละเอียดตามประเด็นที่ถาม:

## 1. Axera AX8850 (Flagship Edge Computing SoC)

เป็นชิปตระกูลสูงสุด (Flagship) ที่ออกแบบมาสำหรับงาน Edge Computing ประสิทธิภาพสูงและอุปกรณ์อิเล็กทรอนิกส์สำหรับผู้บริโภคที่ต้องการอัปเกรดสู่ระบบอัจฉริยะ

- **ส่วนประกอบใน SOC:**
  - **CPU:** Octa-core ARM Cortex-A55 @ 1.7 GHz (พร้อม NEON acceleration และ FPU)
  - **NPU:** Axera Neutron™ NPU engine ที่ออกแบบมาสำหรับงาน AI โดยเฉพาะ
  - **VPU & DSP:** Dual-core VDSP, H.264/H.265 Video Engine และ CV (Computer Vision) Engine
  - **Security:** Crypto 2.0 module (รองรับ Hardware-based AES/DES/SHA และ Secure Boot)
- **Spec ในอุปกรณ์:**
  - **ประสิทธิภาพ AI:** สูงสุด 72.0 TOPS @ INT4 หรือ 18.0 TOPS @ INT8
  - **วิดีโอ:** รองรับ Encoding/Decoding ระดับ 8K @ 30fps หรือถอดรหัสหลายสตรีมพร้อมกัน (สูงสุด 32 ช่องทางที่ 1080p @ 30fps)
  - **หน่วยความจำ:** รองรับ 64-bit LPDDR4/LPDDR4x (สูงสุด 32GB, อัตราการส่งข้อมูล 4266 Mbps)
  - **พอร์ตเชื่อมต่อ:** Dual HDMI 2.0 (Output 4K@60fps), Dual Gigabit Ethernet, USB 3.0 + USB 2.0 (x2), PCIe 2.0 / SATA 3.0
- **การ Apply เอาไปใช้งานของแต่ละ Board:**
  - **Edge AI Box ระดับสูง:** สำหรับระบบวิเคราะห์วิดีโอหลายช่องทางพร้อมกัน (Video Analytics) ในห้างสรรพสินค้าหรือเมืองอัจฉริยะ
  - **ระบบ NVR/DVR อัจฉริยะ:** อุปกรณ์บันทึกวิดีโอเครือข่ายที่รองรับการตรวจจับวัตถุ/ใบหน้าแบบ On-device
  - **อุปกรณ์รันโมเดลขนาดใหญ่:** บอร์ดพัฒนาที่รองรับการ deploy โมเดล LLM/VLM (Large Vision-Language Models) ร่วมกับประมวลผลภาพความละเอียดสูง

## 2. Axera AX650N (Third-Generation High-Computing Intelligent Vision SoC)

เป็นชิปเจนเนอเรชันที่ 3 ที่เน้นสมดุลระหว่างพลังการประมวลผลสูงและการใช้พลังงานต่ำ เป็นที่นิยมในวงการ Computer Vision และอุปกรณ์ AI Box

- **ส่วนประกอบใน SOC:**
  - **CPU:** Octa-core ARM Cortex-A55 @ 1.7 GHz
  - **NPU:** High-efficiency NPU ที่ปรับปรุงสถาปัตยกรรมให้รองรับทั้ง CNN และโมเดลตระกูล Transformer ได้ดี
  - **ISP & VPU:** Axera Smart Vision AI-ISP และตัวเข้ารหัส/ถอดรหัสวิดีโอ H.264/H.265 แบบ Multi-stream
- **Spec ในอุปกรณ์:**
  - **ประสิทธิภาพ AI:** 43.2 TOPS @ INT4 หรือ 10.8 TOPS @ INT8
  - **วิดีโอ:** รองรับการทำงานแบบ Multi-stream สูงสุด 32 วิดีโอพร้อมกัน (Encode/Decode)
  - **จุดเด่นทางซอฟต์แวร์:** ได้รับการปรับแต่งให้รองรับการ deploy โมเดล Transformer บนอุปกรณ์ Edge ได้อย่างมีประสิทธิภาพ (Optimized for on-device Transformers)
- **การ Apply เอาไปใช้งานของแต่ละ Board:**
  - **Smart City & Smart Education:** กล้องและระบบวิเคราะห์พฤติกรรมในพื้นที่สาธารณะหรือห้องเรียนอัจฉริยะ
  - **Intelligent Manufacturing:** ระบบตรวจสอบคุณภาพสินค้า (AOI) ในสายการผลิตที่ต้องการความแม่นยำสูง
  - **AI Vision Box:** บอร์ดสำหรับนักพัฒนา (เช่น ตระกูล Sipeed MaixBox M4N) ที่ใช้สร้างต้นแบบระบบ Computer Vision แบบเรียลไทม์

## 3. Axera AX630C (Fourth-Generation Ultra-High-Definition Intelligent IPC SoC)

เป็นชิปเจนเนอเรชันที่ 4 ที่ออกแบบมาโดยเฉพาะสำหรับตลาดอุตสาหกรรมและกล้อง IP Camera (IPC) ความละเอียดสูง โดยชูจุดขายเรื่องคุณภาพภาพในสภาพแสงน้อย

- **ส่วนประกอบใน SOC:**
  - **CPU:** Dual-core ARM Cortex-A53 @ 1.2 GHz + RISC-V 32-bit E907 core (สำหรับจัดการงานเฉพาะทางแบบประหยัดพลังงาน)
  - **NPU:** AXNeutron 4.0 NPU engine
  - **ISP:** **AXProton 4.0 AI-ISP** (เทคโนโลยีเจ้าของสิทธิบัตรของ Axera ที่โดดเด่นเรื่องการชดเชยแสง)
- **Spec ในอุปกรณ์:**
  - **ประสิทธิภาพ AI:** 3.2 TOPS @ INT8 (และสามารถทำได้สูงถึง 12.8 TOPS ในบางบอร์ดที่ออกแบบพิเศษ เช่น MaixCAM2)
  - **วิดีโอและภาพ:** รองรับ 4K @ 30fps พร้อมเทคโนโลยี **"True Black Light"** (ให้ภาพสีเต็มรูปแบบแบบเรียลไทม์แม้ในสภาพแสงน้อยจัดหรือกลางคืน)
  - **การเชื่อมต่อ:** รองรับ MIPI CSI, USB, และหน่วยความจำแบบ LPDDR/eMMC/SD Card
- **การ Apply เอาไปใช้งานของแต่ละ Board:**
  - **Industrial & Smart Home IPC:** กล้องวงจรปิดระดับอุตสาหกรรมและบ้านอัจฉริยะที่เน้นคุณภาพภาพกลางคืน (Night Vision) โดยไม่ต้องพึ่งพาแสงอินฟราเรด
  - **Edge AI Development Kits:** บอร์ดพัฒนาขนาดเล็กและราคาประหยัด (เช่น M5Stack LLM630 Compute Kit, Sipeed MaixCAM2) สำหรับนักพัฒนาที่ต้องการทดลองรันโมเดล YOLO หรือ LLM ขนาดเล็ก
  - **Robotics & Drones:** หุ่นยนต์บริการหรือโดรนที่ต้องการประมวลผลภาพน้ำหนักเบาแต่มีความแม่นยำสูงในสภาพแสงที่แปรปรวน

## สรุปจุดเด่นร่วมของ SOC ตระกูล Axera

1. **AI-ISP ที่แข็งแกร่ง:** เทคโนโลยี "Black Light Full Color" ของ Axera ถือเป็นจุดขายหลักที่ทำให้ได้ภาพสีคมชัดในสภาพแสงน้อยมาก ซึ่งเหนือกว่าชิปทั่วไปในตลาด
2. **ความยืดหยุ่นของ NPU:** รองรับทั้ง INT8 และ INT4 ช่วยให้สามารถรันโมเดล AI ที่ซับซ้อน (รวมถึงโมเดลภาษาและวิชันขนาดใหญ่) บน Edge Device ได้โดยใช้พลังงานต่ำ
3. **Ecosystem ที่เติบโต:** มีบอร์ดพัฒนา (Development Boards) จากพันธมิตรอย่าง Sipeed และ M5Stack รองรับ ทำให้เข้าถึงได้ง่ายสำหรับนักพัฒนาและ Startup
