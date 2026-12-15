# MPSoC ย่อมาจาก Multi-Processor System-on-Chip

> **[แผนภาพ: MPSoC Architecture — Labeled Schematic Diagram]**
> แสดงสถาปัตยกรรมภายในชิป MPSoC ประกอบด้วย **Processing System (PS)** (Quad-core Arm Cortex-A53, Dual-core Cortex-R5F, Mali GPU, DDR Memory Controller, On-Chip RAM 256KB, Peripherals & I/O) เชื่อมต่อผ่าน **AXI Interconnect (Cache Coherent Interconnect)** ไปยัง **Programmable Logic (PL / FPGA Fabric)** (FPGA Fabric LUTs/Flip-Flops, DSP Slices, Block RAM, PL I/O Banks) และพอร์ตเชื่อมต่อภายนอก (HDMI Output, Ethernet, USB, MIPI Camera)

**MPSoC** ย่อมาจาก **Multi-Processor System-on-Chip** แปลตรงตัวคือ “ชิปตัวเดียว ที่มีโปรเซสเซอร์หลายตัวอยู่ข้างใน”

- ถ้า **SoC ปกติ** = เอา CPU + RAM Controller + I/O มารวมกันในชิปเดียว
- **MPSoC** คือไปอีกขั้น = เอา CPU หลายแบบ + FPGA + GPU + หน่วยประมวลผลเฉพาะทาง มายัดรวมกันในชิปเดียวเลย

## ข้างใน MPSoC มีอะไรบ้าง

### 1. PS - Processing System (ฝั่ง CPU)

ส่วนนี้ทำหน้าที่เหมือนคอมพิวเตอร์ทั่วไป รัน Linux ได้

- **Application Processor:** Quad-core Arm Cortex-A53 - เอาไว้รัน OS, รันแอป, รัน Python, OpenCV
- **Real-Time Processor:** Dual-core Arm Cortex-R5F - เอาไว้ทำงานที่ต้องการเวลาตรงเป๊ะๆ เช่น ควบคุมมอเตอร์, อ่านเซนเซอร์, ตอบสนองแบบ Real-time
- **GPU:** Mali-400 MP2 - แสดงผลกราฟิก, HDMI/DisplayPort

### 2. PL - Programmable Logic (ฝั่ง FPGA)

ส่วนนี้คือจุดที่ทำให้ MPSoC ต่างจากบอร์ดทั่วไป มันคือพื้นที่ว่างที่เราสามารถ “สร้างวงจรฮาร์ดแวร์ขึ้นมาเอง” ได้ เช่น

- สร้าง DPU สำหรับเร่งโมเดล AI
- สร้างวงจร Pre-processing ภาพ
- สร้าง Interface ต่อเซนเซอร์แปลกๆ ที่ไม่มีในท้องตลาด

มันทำงานแบบขนานจริงๆ (Parallel) ไม่ใช่สลับกันทำทีละคำสั่งแบบ CPU

### 3. ตัวเชื่อมกลาง

มี **AXI Interconnect + Memory Controller** เชื่อม PS กับ PL ให้คุยกันได้เร็วๆ ส่งข้อมูลภาพจากกล้องเข้า FPGA แล้วส่งผลกลับมาให้ CPU ได้โดยไม่ต้องผ่าน USB หรือ PCIe

## เปรียบเทียบแบบแยก vs. MPSoC

| ถ้าใช้แบบแยก | ถ้าใช้ MPSoC |
| :--- | :--- |
| CPU รันแอป + GPU รัน AI | CPU รันแอป + FPGA รัน AI แบบ Custom ได้ |
| ถ้าอยากได้วงจรพิเศษ ต้องซื้อชิปเพิ่ม | สร้างวงจรใน FPGA ได้เลย |
| Latency สูงกว่า เพราะข้อมูลต้องวิ่งข้ามบัสภายนอก | Latency ต่ำ เพราะทุกอย่างอยู่ในชิปเดียว |
| กินไฟเยอะ | กินไฟน้อย เหมาะกับ Edge |

### สรุปสั้นๆ ให้จำง่าย

> ***SoC** = ชิป 1 ตัว ทำงานได้ครบ*  
> ***MPSoC** = ชิป 1 ตัว มี CPU หลายตัว + FPGA ในตัว ทำงานได้ครบ + ปรับแต่งฮาร์ดแวร์ได้*

นั่นแหละครับที่ทำให้ KV260 เอาไปทำ Vision AI ที่ Edge ได้ดี เพราะมันเอา CPU ไว้คุมระบบ แล้วโยนงานหนักๆ อย่าง AI Inference ไปให้ FPGA ทำแทน

---

## ทำไมต้องเอา Processor กับ FPGA มารวมกัน ข้อดีคืออะไร และแต่ละตัวทำหน้าที่อะไร

เพราะ **Processor** กับ **FPGA** เก่งคนละแบบครับ ถ้าใช้แค่อย่างใดอย่างหนึ่ง มันจะติดข้อจำกัดของตัวเองตลอด การเอามารวมกันในชิปเดียวเลยเป็นการเอาข้อดีของทั้ง 2 ฝั่งมาใช้พร้อมกัน

> **[แผนภาพ: MPSoC: Combining CPU & FPGA — Heterogeneous Computing]**
> แสดงการผสานการทำงานแบบ Sequential Processing ของ CPU (PS) กับ Parallel Processing ของ FPGA (PL) ในท่อส่งข้อมูล **Camera Input → FPGA (Image Preprocessing, AI Accelerator, Real-Time Signal Processing) → Processed Data via AXI Interconnect → CPU (Linux App, System Control, Networking) ↔ Shared DDR Memory** เพื่อได้ทั้ง Low Latency, High Performance & Efficiency, Flexibility & Reusability และ Energy Efficiency

### 1. Processor ทำหน้าที่อะไร

Processor หรือ CPU คือ “สมองที่ยืดหยุ่น”

**จุดแข็ง:**
- ทำงานได้หลายอย่าง สลับงานไปมาได้
- เขียนโปรแกรมง่าย ใช้ C / Python / Linux ได้เลย
- เหมาะกับงานที่ logic ซับซ้อน แต่ไม่ต้องเร็วมาก

**ใน MPSoC มันทำหน้าที่:**
- รัน Linux / Ubuntu
- รันแอปพลิเคชัน, จัดการไฟล์, เชื่อมต่อ Network, MQTT, Cloud
- ควบคุมระบบรวม เช่น สั่งให้กล้องถ่าย, สั่งให้ FPGA เริ่มทำงาน, แสดงผลขึ้นจอ
- งาน Decision: ถ้า AI บอกว่าเจอรถ ให้ทำอะไรต่อ

**จุดอ่อน:** มันทำงานแบบ Sequential คือทำทีละคำสั่ง ถ้าต้องประมวลผลภาพ 1 เฟรมที่มี Pixel เป็นล้านจุด มันจะช้า เพราะต้องไล่ทำทีละจุด

### 2. FPGA ทำหน้าที่อะไร

FPGA คือ “วงจรที่เราสร้างขึ้นมาเองได้”

**จุดแข็ง:**
- ทำงานแบบ Parallel แท้ๆ ทำพร้อมกันได้หลายร้อยหลายพันจุดในเวลาเดียวกัน
- เวลาตอบสนอง Deterministic คือรู้เลยว่าจะเสร็จในกี่ Clock ไม่มีอาการกระตุกเพราะ OS มาแทรก
- ประหยัดไฟมากเมื่อเทียบกับ GPU สำหรับงานเดิมซ้ำๆ

**ใน MPSoC มันทำหน้าที่:**
- **Pre-processing ภาพ:** Resize, Crop, แปลงสี, Denoise แบบ Real-time
- **AI Accelerator (DPU):** รัน Convolution ของโมเดล YOLO / Classification
- **Interface แปลกๆ:** ต่อเซนเซอร์ที่ไม่มีขายทั่วไป เช่น กล้อง MIPI แบบ Custom, ส่งข้อมูลแบบ LVDS
- **Real-time I/O:** อ่าน Encoder, ควบคุม PWM, อ่าน ADXL355 ที่ 1kHz แบบไม่พลาดสัก Sample

**จุดอ่อน:** เขียนยาก ต้องใช้ HDL / HLS, แก้ Logic ทีต้อง Compile ใหม่ และไม่เหมาะกับงานที่ Logic เปลี่ยนบ่อยๆ แบบแอปพลิเคชัน

### 3. ทำไมต้องเอามารวมกันในชิปเดียว

ถ้าแยกกันเป็น 2 ชิป จะเจอปัญหา 3 ข้อใหญ่:

- **ข้อดี 1: Latency ต่ำมาก**  
  ข้อมูลไม่ต้องวิ่งผ่าน PCIe / USB / Ethernet ออกไปนอกชิป (`กล้อง -> FPGA ประมวลผล -> CPU รับผลเลย`) อยู่ในชิปเดียวกัน ส่งผ่าน AXI Bus เร็วระดับ GB/s งานอย่างตรวจจับวัตถุ หรือควบคุมหุ่นยนต์ที่ต้องตอบสนองในไม่กี่มิลลิวินาที จะเห็นผลชัดมาก
- **ข้อดี 2: กินไฟน้อย + ขนาดเล็ก**  
  แทนที่จะต้องมีบอร์ด CPU 1 บอร์ด + บอร์ด FPGA 1 บอร์ด + วงจรเชื่อมต่อ เหลือแค่ชิปเดียว เหมาะกับ Edge Device ที่ต้องติดบนเสาไฟ, บนหุ่นยนต์, บนเครื่องจักร ที่ไม่มีที่ระบายความร้อนเยอะ
- **ข้อดี 3: แบ่งงานกันทำ คนละหน้าที่ (Heterogeneous Computing)**

| งานแบบไหน | ให้ใครทำ | เพราะอะไร |
| :--- | :--- | :--- |
| รัน Linux, Python, Web Server, ส่ง MQTT | Processor | ยืดหยุ่น แก้โค้ดง่าย |
| ประมวลผลภาพทุก Pixel ซ้ำๆ | FPGA | ทำพร้อมกันได้ เร็วและนิ่ง |
| รันโมเดล AI | FPGA (DPU) | Convolution เป็นงาน Parallel ล้วนๆ |
| ควบคุม Real-time ตรงเวลาเป๊ะ | FPGA / Cortex-R5F | ไม่โดน OS ขัดจังหวะ |

## ยกตัวอย่างให้เห็นภาพ

สมมติทำระบบ **นับรถจากกล้อง** บน KV260:

1. **FPGA:** รับภาพจากกล้อง -> Resize -> รัน YOLO หารถ -> ส่งแค่พิกัดกล่อง `(x,y,w,h)` ออกมา
2. **Processor:** รับพิกัดมา -> นับรถ -> ถ้ารถติดเกิน 10 คัน ให้ส่งแจ้งเตือนขึ้น Cloud -> แสดงผลบน HDMI

ถ้าให้ CPU ทำทั้งหมดตั้งแต่รับภาพ จะได้แค่ 5-10 FPS และ CPU ร้อน แต่พอแบ่งให้ FPGA ทำส่วนหนักๆ จะได้ 30-60 FPS แบบนิ่งๆ CPU ยังว่างไปทำงานอื่นได้อีก

## สรุปจำง่ายๆ

> *Processor = คนจัดการ คิดซับซ้อน ยืดหยุ่น*  
> *FPGA = คนงานโรงงาน ทำซ้ำๆ เร็วๆ พร้อมกันหลายคน ตรงเวลาเป๊ะ*  
> *MPSoC = เอาทั้ง 2 คนมาอยู่ในห้องเดียวกัน ไม่ต้องเดินส่งเอกสารหากัน*

ถ้าไม่มี FPGA ก็ต้องใช้ GPU ซึ่งแรงแต่กินไฟเยอะและทำ Custom Interface ไม่ได้ ถ้าไม่มี Processor ก็ต้องเขียนทุกอย่างเป็นวงจร ซึ่งทำแอปยากมาก
