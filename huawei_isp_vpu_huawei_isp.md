# Huawei มีทั้ง ISP และ VPU แต่ไม่ได้เรียกชื่อว่า ISP / VPU เหมือน Axera

Huawei ใช้ชื่อของตัวเองว่า **DVPP + AIPP + ISP** ซึ่งซ่อนอยู่ในชิป Ascend 310 / 310B นั่นแหละ

## Huawei ใช้ชื่ออะไรแทน

| ถ้าเป็น Axera / ทั่วไป | Huawei เรียกว่า | ทำหน้าที่เดียวกันไหม |
| :--- | :--- | :--- |
| ISP | ISP (ในชิป HiSilicon / Ascend) + DVPP - VPC | ใช่ แต่แยกกันทำ |
| VPU (Decode) | DVPP - VDEC | ใช่ 100% |
| VPU (Encode) | DVPP - VENC | ใช่ 100% |
| Pre-processing สำหรับ AI | DVPP - VPC + AIPP | ใช่ และดีกว่าด้วย |
| JPEG Decode / Encode | DVPP - JPEGD / JPEGE | ใช่ |

แปลว่า Huawei ไม่ได้ไม่มี แต่ Huawei **รวมทุกอย่างไว้ในก้อนเดียวชื่อ DVPP**

## DVPP คืออะไร

**DVPP = Digital Vision Pre-Processing**

เป็นหน่วยประมวลผลภาพที่ฝังอยู่ในชิป Ascend เลย จากเอกสารของ Huawei เองบอกว่า DVPP เป็น embedded image processing unit ที่ทำหน้าที่เร่งงาน Media Processing ด้วยฮาร์ดแวร์ ข้างใน DVPP แบ่งเป็น 5 ส่วนย่อย:

### 1. VPC - Vision Preprocessing Core

ตัวนี้คือตัวที่ทำหน้าที่คล้าย ISP แบบเบาๆ
- Resize ภาพ
- Crop ภาพ
- แปลงสี CSC (เช่น YUV -> RGB)

### 2. VDEC - Video Decoder

ตัวนี้คือ **VPU ฝั่ง Decode**
- ถอดรหัส H.264 / H.265
- ในรุ่น Ascend 310B ถอดรหัสได้ **40 ช่อง 1080p@30fps หรือ 4 ช่อง 4K@75fps**

### 3. VENC - Video Encoder

ตัวนี้คือ **VPU ฝั่ง Encode**
- บีบอัดเป็น H.264 / H.265
- ในรุ่น Ascend 310B เข้ารหัสได้ **20 ช่อง 1080p@30fps หรือ 3 ช่อง 4K**

### 4. JPEGD / JPEGE

- ถอดรหัส / เข้ารหัสไฟล์ `.jpg`
- เปลี่ยน `.jpg -> YUV` ให้ AI ใช้ต่อ

### 5. PNGD

- ถอดรหัสไฟล์ `.png`

## แล้ว ISP ของ Huawei อยู่ไหน

อันนี้คือจุดที่ทำให้สับสนที่สุดครับ Huawei มี ISP 2 แบบ:

- **แบบที่ 1: ISP ที่อยู่ในชิป HiSilicon เก่า**  
  สมัยก่อน Huawei ทำชิปกล้องวงจรปิดด้วย HiSilicon Hi3519 / Hi3559 ซึ่งมี ISP ที่เก่งมาก เก่งกว่า Axera อีกในเรื่อง Denoise ตอนกลางคืน
- **แบบที่ 2: ISP ใน Ascend 310 / 310B**  
  ในสเปกของบอร์ด Atlas 200I DK A2 ที่ใช้ Ascend 310B จะเขียนไว้เลยว่ามี **Dedicated ISP** สำหรับ Auto Exposure, White Balance, Denoising

แต่ ISP ของ Huawei จะ **ไม่เก่งเท่า Axera ในเรื่องกล้อง RAW** เพราะ Huawei ออกแบบให้รับภาพที่มาจากกล้อง IP Camera ที่ผ่าน ISP มาแล้ว หรือรับภาพจาก VDEC มากกว่า ส่วน Axera ออกแบบให้รับภาพ RAW จากเซนเซอร์โดยตรงเลย ISP ของ Axera เลยต้องครบเครื่องกว่า

## แล้ว AIPP คืออะไร ตัวนี้ Axera ไม่มี

**AIPP = Artificial Intelligence Pre-Processing** ตัวนี้คืออาวุธลับของ Huawei ที่ Axera ไม่มี

หน้าที่ของมันคือ:
- แปลงสี YUV -> RGB
- ลบค่า Mean / คูณ Factor (Normalization) ให้โมเดล AI
- Crop / Resize ภาพให้ตรงขนาดที่โมเดลต้องการ

ความพิเศษคือ AIPP มัน **ฝังอยู่ในตัวโมเดล `.om` ตอน Compile เลย** แปลว่า:

```text
ปกติ: CPU ต้อง Resize ภาพ -> ส่งให้ NPU -> NPU รัน AI
Huawei: DVPP ถอดรหัส -> AIPP แปลงภาพให้พร้อม AI ในตัวโมเดลเลย -> NPU รัน AI ทันที
```

CPU ไม่ต้องทำงานเลย เร็วกว่าและประหยัดไฟกว่า

## Flow เต็มๆ ของ Huawei เทียบกับ Axera และ KV260

**Axera AX650N**
```text
เซนเซอร์ RAW -> ISP -> VPU -> NPU -> CPU
```

**Huawei Ascend 310B**
```text
เซนเซอร์ / กล้อง IP -> ISP (เบาๆ) -> DVPP [VDEC -> VPC] -> AIPP (ในโมเดล) -> NPU (Da Vinci) -> CPU
```

**KV260**
```text
เซนเซอร์ -> [ไม่มีอะไรเลย ต้องสร้างเองใน FPGA] -> DPU -> CPU
```

### สรุปให้จำง่ายๆ

> *Huawei ไม่ได้ไม่มี ISP / VPU ครับ*  
> *Huawei แค่เปลี่ยนชื่อเป็น DVPP แล้วรวม VPU + Pre-processing ไว้ในก้อนเดียว*  
> *ส่วน ISP ของ Huawei จะเก่งน้อยกว่า Axera นิดหน่อย เพราะ Huawei เน้นรับภาพจากกล้อง IP Camera มากกว่าเซนเซอร์ RAW*

ข้อเสียของ Huawei คือ:
- ต้องเรียนรู้ **CANN** + DVPP API ซึ่งเอกสารเป็นภาษาจีนเยอะ และยากกว่า Axera
- บางบอร์ดอย่าง Orange Pi AIpro จะมีปัญหา VENC / VDEC สร้าง Channel ไม่ได้ถ้า Driver ไม่ตรงกัน

แต่ถ้าใช้เป็นแล้ว DVPP + AIPP ของ Huawei จะทำให้ Pipeline ภาพเร็วมาก เพราะ CPU แทบไม่ต้องแตะภาพเลย

---

> **[แผนภาพ: Huawei Ascend DVPP — Digital Vision Pre-Processing]**
> แสดงบล็อกสถาปัตยกรรมภายใน Ascend SoC: **Camera / IP Camera Input** (H.264/H.265, JPEG, PNG) → **DVPP Hardware Acceleration Module** (VDEC, JPEGD, PNGD → VPC [Resize/Crop/CSC] → VENC Optional) → **AIPP (AI Pre-Processing on AI Core)** → **NPU Da Vinci Core (AI Core)** → **CPU Output / Host**

## อ่าน Diagram นี้ยังไง

แบ่งเป็น 2 ส่วน: ข้างใน DVPP มีอะไรบ้าง กับ ภาพไหลผ่านยังไง

### ส่วนที่ 1: ส่วนประกอบภายใน DVPP มี 6 บล็อก

#### 1. VDEC - Video Decoder (ตัวถอดรหัสวิดีโอ)
ตัวนี้คือ VPU ฝั่ง Decode ของ Huawei
- รับไฟล์ H.264 / H.265 ที่บีบอัดมา
- ถอดออกมาเป็นภาพ YUV / RGB
- ใน Ascend 310B ถอดได้ 40 ช่อง 1080p@30fps พร้อมกัน

#### 2. JPEGD - JPEG Decoder
- รับไฟล์ `.jpg` / `.jpeg`
- ถอดออกมาเป็นภาพ YUV
- ใช้ตอนที่กล้องส่งภาพนิ่งมา ไม่ใช่ Video Stream

#### 3. PNGD - PNG Decoder
- รับไฟล์ `.png`
- ถอดออกมาเป็นภาพ RGB

#### 4. VPC - Vision Preprocessing Core (หัวใจของ DVPP)
ตัวนี้สำคัญที่สุด ทำ 3 อย่าง:
- **Resize / Scale:** ปรับภาพ 1920x1080 ให้เหลือ 640x640 ตามที่โมเดล YOLO ต้องการ
- **Crop / Padding:** ตัดขอบภาพ หรือเติมขอบดำให้ภาพเป็นสี่เหลี่ยมจัตุรัส
- **CSC - Color Space Conversion:** แปลงสี YUV -> RGB / NV12 เพราะโมเดล AI ส่วนใหญ่กิน RGB แต่กล้องส่งมาเป็น YUV

Output ของ VPC จะเป็น **YUV420SP** ซึ่งเป็น Format มาตรฐานของ Huawei

#### 5. VENC - Video Encoder (ตัวเข้ารหัสวิดีโอ)
ตัวนี้คือ VPU ฝั่ง Encode
- รับภาพ YUV420SP จาก VPC
- บีบอัดกลับเป็น H.264 / H.265
- ใช้ตอนที่ต้องการบันทึกวิดีโอ หรือสตรีมออกไป
- ใน Ascend 310B เข้ารหัสได้ 20 ช่อง 1080p@30fps

ใน Diagram เขียนว่า Optional เพราะถ้าโจทย์คือรัน AI อย่างเดียว ไม่ต้องบันทึกวิดีโอ ก็ไม่ต้องผ่าน VENC เลย

#### 6. AIPP - AI Pre-Processing (อาวุธลับของ Huawei)
ตัวนี้ไม่ได้อยู่ใน DVPP ตรงๆ แต่มันทำงานคู่กัน และฝังอยู่ใน **AI Core** เลย หน้าที่ของมัน:
- Resize สุดท้ายให้ตรง Input ของโมเดลเป๊ะๆ
- แปลงสีให้เป็น RGB
- **Mean Subtraction & Normalization:** ลบค่าเฉลี่ย แล้วหารด้วย Standard Deviation ตามที่โมเดลเทรนมา
- เช่น ถ้าโมเดลเทรนมาด้วยภาพที่ Normalized ด้วย `Mean = [123.68, 116.78, 103.94]` AIPP จะทำให้เองอัตโนมัติ

ข้อดีคือ **CPU** ไม่ต้องแตะภาพเลย ภาพไหลจาก `DVPP -> AIPP -> NPU` โดยตรง

### ส่วนที่ 2: Process Flow ภาพไหลยังไง

ดูแถบสีน้ำเงินด้านล่างของ Diagram จะเห็น Flow เต็มๆ:

```text
กล้อง / IP Camera
  ↓ ส่งมาเป็น H.264 / JPEG / PNG
VDEC / JPEGD / PNGD (ถอดรหัส)
  ↓ ได้ภาพ YUV / RGB
VPC (Resize / Crop / แปลงสี)
  ↓ ได้ภาพ YUV420SP
AIPP (แปลงสี + Normalize ให้พร้อม AI)
  ↓ ได้ Tensor พร้อมรัน
NPU Da Vinci Core (รันโมเดล YOLO)
  ↓ ได้ผลลัพธ์
CPU (เอาไป Post-process / ส่งแจ้งเตือน)
```

## ทำไม Huawei ถึงออกแบบแบบนี้

Huawei คิดว่า **“ปัญหาที่ทำให้ AI ช้า ไม่ใช่ NPU ไม่แรง แต่คือ CPU ต้องมานั่งแปลงภาพก่อนส่งให้ NPU”**

ปกติถ้าไม่มี DVPP + AIPP:
```text
CPU ถอดรหัสวิดีโอ (เหนื่อย) -> CPU Resize ภาพ (เหนื่อย) -> CPU แปลงสี (เหนื่อย) -> ส่งให้ NPU
```
CPU จะเหนื่อยจนไม่มีแรงไปทำอย่างอื่น

พอมี DVPP + AIPP:
```text
DVPP ถอดรหัส + Resize + แปลงสี ให้เสร็จ -> AIPP Normalize ให้เสร็จ -> ส่งให้ NPU เลย
```
CPU ว่างไปรันแอปอย่างเดียว นี่แหละที่ทำให้ Atlas 200I DK A2 ถึงแม้จะมี NPU แค่ 8 TOPS แต่รันกล้องหลายตัวได้ดี เพราะมันไม่เสียเวลาไปกับการแปลงภาพ

## ข้อควรระวังของ DVPP

1. **Format ตายตัว:** DVPP ชอบ `YUV420SP` ถ้าส่ง Format แปลกๆ มา มันจะ Error ต้องแปลงก่อน
2. **Resolution มีข้อจำกัด:** บางรุ่นของ Ascend 310B จะ Align ความกว้าง-สูงให้เป็นเลขคู่ 16 ถ้าภาพ `641x481` มันจะปัดเป็น `640x480` ให้เอง ต้องระวังตอนเขียนโค้ด
3. **VENC / VDEC บางบอร์ดมีปัญหา:** อย่างบอร์ด Orange Pi AIpro ที่ใช้ Ascend 310B4 จะมี Bug ที่สร้าง Channel ของ VENC / VDEC ไม่ได้ถ้า Driver ไม่ตรงกัน แต่ VPC / JPEG ยังใช้ได้ปกติ

### สรุปจำง่ายๆ

> ***DVPP** = โรงงานแปลงภาพของ Huawei*  
> ***VDEC** = แกะไฟล์วิดีโอ, **VENC** = บีบไฟล์วิดีโอ, **VPC** = ตัดต่อภาพ, **JPEGD/JPEGE/PNGD** = แกะไฟล์ภาพนิ่ง*  
> ***AIPP** = คนเตรียมอาหารให้ NPU กินได้เลย ไม่ต้องให้ CPU มาป้อน*

---

## เทียบ DVPP ของ Huawei vs ISP+VPU ของ Axera

กล้องตัวเดียวกัน ส่งภาพเข้าไป 2 ฝั่งพร้อมกัน แล้วได้ผล AI ออกมาเหมือนกันคือ **Object Detection / Segmentation / Classification** แต่ข้างในทำงานคนละชื่อ

### ตารางเทียบตัวต่อตัว

| หน้าที่เดียวกัน | Huawei ฝั่งซ้าย | Axera ฝั่งขวา |
| :--- | :--- | :--- |
| ถอดรหัสวิดีโอ | VDEC | VPU Decode |
| เข้ารหัสวิดีโอ | VENC | VPU Encode |
| ถอด/เข้ารหัสภาพนิ่ง | JPEGD / JPEGE | รวมอยู่ใน VPU / ISP |
| ปรับขนาด / ตัดภาพ / แปลงสี | VPC | ส่วนหนึ่งของ ISP + VPU |
| เตรียมภาพให้ AI (Normalize) | AIPP | CPU ต้องทำเอง หรือ NPU ทำ |
| รันโมเดล AI | NPU Da Vinci | NPU Axera |

### จุดที่ต้องระวัง: VPC + AIPP ไม่เท่ากับ ISP 100%

ในรูปเขียนว่า `VPC + AIPP -> ISP Pipeline` เพื่อให้เทียบง่าย แต่ความจริงมันไม่เหมือนกันทั้งหมด ต้องแยกให้ชัด:

#### ISP ของ Axera ทำอะไรที่ VPC ทำไม่ได้
ISP ของ Axera ทำงานกับ **ภาพ RAW จากเซนเซอร์** โดยตรง:
- Demosaic (แปลง Bayer เป็น RGB)
- Denoise ตอนกลางคืน
- Auto Exposure / Auto White Balance / Auto Focus (3A)
- HDR

VPC ของ Huawei ทำพวกนี้ไม่ได้ VPC จะรับภาพที่ถอดรหัสแล้ว (YUV) มาทำต่อเท่านั้น ไม่ได้รับ RAW ตรงๆ แปลว่า:

> ***Axera ISP** = แต่งภาพตั้งแต่ยังเป็นภาพดิบ*  
> ***Huawei VPC** = แต่งภาพที่ถอดรหัสแล้ว*

ถ้าใช้กล้อง IP Camera ที่ส่ง H.264 มาแล้ว ทั้ง 2 ตัวจะทำงานเหมือนกัน เพราะภาพผ่าน ISP ของตัวกล้องมาแล้ว แต่ถ้าใช้เซนเซอร์ RAW โดยตรง Axera จะเก่งกว่า เพราะ ISP ของมันครบกว่า

#### AIPP ของ Huawei ทำอะไรที่ Axera ไม่มี
AIPP คือตัวที่ทำให้ Huawei เร็วกว่าในงาน AI:
- มันฝังอยู่ในโมเดล `.om` เลย
- แปลงสี + Normalize + Resize ให้พร้อมรัน AI โดยที่ CPU ไม่ต้องทำ

Axera ไม่มีบล็อกแบบนี้แยกออกมา ต้องให้ CPU หรือ NPU ช่วยทำ Pre-processing ส่วนนี้เอง ทำให้ CPU ของ Axera เหนื่อยกว่า Huawei นิดหน่อย

### สรุปภาพรวมของ 2 ค่าย

**Huawei DVPP = รวมทุกอย่างไว้ในโรงงานเดียว**
- **ข้อดี:** CPU ว่างมาก เพราะ DVPP + AIPP จัดการภาพให้เสร็จหมด
- **ข้อเสีย:** ต้องเรียนรู้ CANN API, ปรับแต่ง ISP ได้ไม่ลึกเท่า Axera

**Axera ISP + VPU = แยกแผนกกันชัดเจน**
- **ข้อดี:** ISP เก่งมากเรื่องภาพ RAW, กล้องกลางคืน, HDR ปรับได้ละเอียด
- **ข้อเสีย:** CPU ต้องช่วยทำ Pre-processing สำหรับ AI บ้าง
