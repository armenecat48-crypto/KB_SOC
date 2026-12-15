# Flow ของงานจริง: อ่าน Vibration จาก ADXL355 + กล้อง (FPGA Filtering + CPU Anomaly Detection)

> **[แผนภาพ: Bridge Vibration Monitoring System — Architecture]**
> แสดงสถาปัตยกรรมระบบเฝ้าระวังสะพาน: **Bridge / Structure** (ADXL355 Accelerometer @ 1kHz, 1080p RGB Camera @ 30 FPS) → **FPGA Processing Unit** (SPI Data Acquisition @ 1kHz → Digital Low-Pass Filter FIR Cutoff 50Hz → 1024-point FFT Processing & Buffering) → **AXI / DMA Data Transfer** → **CPU / Edge Compute (Cortex-A53 Linux)** (Vibration Anomaly Detection @ 1Hz + YOLO Vision Inference @ 30 FPS → MQTT Data Publish) → **Cloud Platform (MQTT Broker TLS/SSL, Storage & Alerting)** → **Web Dashboard / Monitoring (Grafana/Web UI, Live FFT Plot, Camera View + YOLO)**

## ภาพรวมระบบ

หลักการคือ **อย่าให้ CPU ไปนั่งอ่านเซนเซอร์ 1,000 ครั้งต่อวินาที** เพราะ CPU ต้องรัน Linux, รันกล้อง, รัน Network ด้วย ถ้าไปเสียเวลาอ่าน SPI ตลอดเวลา มันจะสะดุดและพลาด Sample ได้ เลยแบ่งงานแบบนี้:

> ***FPGA** = เก็บข้อมูลดิบให้ครบ ไม่พลาดแม้แต่ Sample เดียว + กรองให้สะอาด*  
> ***CPU** = เอาข้อมูลที่สะอาดแล้ว มาคิดต่อว่าผิดปกติไหม*

## Flow เต็ม 7 ขั้น

### 1. ADXL355 -> FPGA (SPI @ 1kHz)

**ทำใน FPGA (PL)**

- FPGA สร้างวงจร **SPI Master** ขึ้นมาเอง อ่าน ADXL355 แบบ Hard Real-time
- อ่าน 3 แกน X, Y, Z ที่ **1,000 Hz** เป๊ะๆ ไม่โดน Linux ขัดจังหวะ
- ใส่ Timestamp ให้ทุก Sample ตั้งแต่ตอนอ่านเลย

ถ้าใช้ CPU อ่านเองจะเจอปัญหา Jitter คือบางทีได้ 950Hz บางที 1050Hz เพราะ OS ไปทำงานอื่นแทรก

### 2. FPGA: Filtering + Pre-processing

**ทำใน FPGA (PL) - นี่คือหัวใจ**

ใน FPGA เราสร้าง Pipeline แบบนี้ ให้ข้อมูลไหลผ่านตลอด:

```text
Raw Data (1kHz) -> DC Removal -> Low-pass Filter (FIR) -> Downsample -> Buffer
```

- **DC Removal:** ตัดค่า Offset / แรงโน้มถ่วงออก เหลือแค่ Vibration จริงๆ
- **Low-pass FIR Filter:** ตัด Noise ความถี่สูงที่ไม่ได้สนใจออก เช่น ตัดที่ 100Hz เหลือแค่ความถี่สะพาน
- **Decimation:** ถ้าต้องการ อาจลดจาก 1kHz เหลือ 200Hz เพื่อให้ CPU คิดง่ายขึ้น
- **Ring Buffer (BRAM):** เก็บข้อมูลล่าสุดไว้ใน FPGA เช่น 10 วินาทีล่าสุด

**ข้อดี:** ข้อมูลที่ส่งให้ CPU คือข้อมูลที่สะอาดแล้ว ไม่ต้องส่ง Raw 1kHz ขึ้นไปให้ CPU กรองเอง

### 3. กล้อง -> FPGA -> CPU

**ทำร่วมกัน**

- กล้อง MIPI / USB ส่งภาพเข้า FPGA
- FPGA ทำ **Resize + Color Convert** ให้พร้อมสำหรับโมเดล เช่น จาก 1080p -> 640x640
- ส่งภาพที่พร้อมแล้วให้ CPU ผ่าน DDR Memory

ถ้าให้ CPU มา Resize เอง จะกิน CPU ไปเยอะมาก

### 4. FPGA -> CPU (ผ่าน AXI + DMA)

**จุดเชื่อมต่อ**

FPGA ไม่ได้ส่งข้อมูลทีละตัวให้ CPU แต่จะใช้ **AXI DMA** ส่งเป็นก้อน เช่น ทุกๆ 1 วินาที ส่งข้อมูล Vibration ที่กรองแล้ว 1,000 Samples + ภาพ 1 เฟรม ไปให้ CPU ทีเดียว CPU แค่รอรับ Interrupt ว่า “ข้อมูลพร้อมแล้ว” แล้วค่อยมาอ่าน

### 5. CPU: Anomaly Detection (บน Cortex-A53)

**ทำใน Processor (PS)**

ตรงนี้คือที่ CPU เก่งที่สุด เพราะ Logic ซับซ้อน เปลี่ยนบ่อย

#### 5.1 สำหรับ Vibration

```python
# CPU รับข้อมูลที่ FPGA กรองแล้วมา
data = read_from_fpga() # 1000 samples

# 1. ทำ FFT หาความถี่เด่น
freq, spectrum = fft(data)

# 2. เทียบกับ Baseline ปกติ
if peak_freq_shift > threshold:
    anomaly = True

# 3. คำนวณ RMS, Kurtosis, Crest Factor
# ถ้า RMS พุ่งขึ้นผิดปกติ = สะพานสั่นแรงกว่าปกติ
```

#### 5.2 สำหรับกล้อง

- รันโมเดล YOLO บน DPU ใน FPGA หรือรันบน CPU ก็ได้
- ตรวจว่ารถบรรทุกหนักวิ่งผ่านไหม, มีรอยร้าวไหม, มีคนเดินบนสะพานไหม

**ทำไมต้องทำตรงนี้บน CPU?** เพราะ Threshold, โมเดล, กฎการแจ้งเตือน มันเปลี่ยนบ่อย แก้ Python ง่ายกว่าแก้วงจร FPGA เยอะ

### 6. Fusion: เอา 2 ข้อมูลมารวมกัน

**ทำใน CPU**

นี่คือจุดที่ระบบนี้เก่งกว่าการใช้เซนเซอร์อย่างเดียว:

> *ถ้า Vibration พุ่ง + กล้องเห็นรถบรรทุก 10 ล้อวิ่งผ่าน = ปกติ ไม่ต้องแจ้งเตือน*  
> *ถ้า Vibration พุ่ง + กล้องไม่เห็นรถเลย = ผิดปกติ! ต้องแจ้งเตือน*

ถ้าไม่มีกล้อง เราจะแยก 2 เคสนี้ไม่ออกเลย

### 7. ส่งขึ้น Cloud / Edge

**ทำใน CPU**

- **ถ้าปกติ:** ส่งแค่ Summary ขึ้น Cloud ทุก 1 นาที เช่น `RMS = 0.02g, Peak Freq = 3.2Hz`
- **ถ้าผิดปกติ:** ส่ง Event ทันที ผ่าน MQTT + ส่งภาพ Snapshot + คลิปสั้น 5 วินาที + ข้อมูล Vibration ดิบ 10 วินาทีย้อนหลังที่เก็บไว้ใน FPGA Buffer
- ไม่ต้องส่ง Raw 1kHz ขึ้น Cloud ตลอดเวลา ประหยัด Bandwidth มาก

## สรุปการแบ่งงาน

| ขั้นตอน | ใครทำ | ทำไม |
| :--- | :--- | :--- |
| อ่าน SPI ADXL355 @1kHz | FPGA | ตรงเวลาเป๊ะ ไม่พลาด Sample |
| DC Removal + FIR Filter | FPGA | งานซ้ำๆ Parallel เร็ว |
| Resize ภาพ | FPGA | ประหยัด CPU |
| FFT + Anomaly Detection | CPU | Logic ซับซ้อน แก้บ่อย |
| YOLO ตรวจรถ | FPGA (DPU) | งาน AI แบบ Parallel |
| Fusion + ตัดสินใจแจ้งเตือน | CPU | ต้องใช้ Logic รวมหลายแหล่ง |
| ส่ง MQTT / Dashboard | CPU | รัน Linux / Network ง่าย |

## ถ้าจะเริ่มทำจริง บน KV260 ต้องเริ่มจากอะไร

1. **เริ่มจาก FPGA ก่อน:** เขียน SPI Master + FIR Filter ด้วย HLS ใน Vitis HLS
2. **ต่อ AXI DMA:** ให้ FPGA ส่งข้อมูลเข้า **DDR** ได้
3. **เขียน Python บน CPU:** อ่านข้อมูลจาก DMA แล้วทำ FFT + Threshold ง่ายๆ ก่อน
4. **ค่อยเพิ่มกล้อง:** เอาภาพมา Fusion ทีหลัง
