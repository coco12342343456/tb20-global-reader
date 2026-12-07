# TB2\0 Global Blind-Ready Universal Reader (Zero-Cloud)

เครื่องอ่านนิยายและข้อความออฟไลน์ขนาดเบา (~12 KB) ออกแบบมาเพื่อผู้พิการทางสายตาและทุกคน ทำงานแบบ **Zero-Cloud 100%** (ไม่มีการอัปโหลดไฟล์ขึ้นเซิร์ฟเวอร์ อ่านประมวลผลภายในเครื่องผู้ใช้โดยตรง) รองรับการสลับเสียงอ่านอัตโนมัติตามภาษาของตัวอักษรในเครื่อง

A lightweight (~12 KB), 100% offline **Zero-Cloud** novel and text reader engineered for blind and visually impaired users. Processes files locally in the browser with automatic multi-language OS voice routing and 44-character streaming frames.

---

## จุดเด่นของระบบ / Key Features
* **Zero-Cloud & ปลอดลิขสิทธิ์ (Bring Your Own File):** ตัวซอฟต์แวร์เป็นเครื่องเล่นเปล่า ไม่มีเนื้อหาที่มีลิขสิทธิ์ติดมาด้วย ผู้ใช้เปิดไฟล์ `.txt` หรือวางข้อความจากคลิปบอร์ดได้เองโดยไม่ส่งข้อมูลออกนอกเครื่อง
* **Blind-First UX (ใช้งานได้โดยไม่ต้องมองจอ):**
  * **Any-Key Voice Wake:** เปิดหน้าเว็บแล้วกดปุ่มใดก็ได้ 1 ครั้งเพื่อฟังเสียงต้อนรับและคำแนะนำปุ่มกด
  * **Audio Cues:** เสียงสัญญาณ Beep สังเคราะห์แยกสถานะการเล่น หยุด ข้ามเฟรม และเปลี่ยนฉาก
  * **Auto-Bookmark:** บันทึกตำแหน่งเฟรมล่าสุดแยกตามชื่อไฟล์อัตโนมัติ
* **44-Character Streaming Frame:** ตัดคำตามขอบคำของแต่ละภาษา (`Intl.Segmenter`) ไม่ให้คำขาดกลางคัน รองรับไฟล์นิยายขนาดยาวนับพันหน้าโดยไม่กิน RAM
* **Multi-Language & Multi-Style Auto-Parser:** ตรวจจับและสลับเสียงอ่านอัตโนมัติตามแพ็กเสียงที่ติดตั้งอยู่ในระบบปฏิบัติการ (ไทย, อังกฤษ, จีน, ญี่ปุ่น, เกาหลี, อินเดีย, เวียดนาม, ยุโรป ฯลฯ) พร้อมแยกโทนเสียงผู้บรรยาย บทพูด เสียงกระซิบ เสียงตะโกน และความคิดในใจ

---

## วิธีใช้งาน / How to Use
1. **แตกไฟล์ ZIP** ออกมาเป็นโฟลเดอร์ปกติ (ห้ามเปิดไฟล์ `index.html` จากข้างในหน้าต่าง ZIP โดยตรง)
2. ดับเบิลคลิกเปิดไฟล์ **`index.html`** ด้วยเบราว์เซอร์ **Google Chrome** หรือ **Microsoft Edge**
3. กดปุ่ม **`Spacebar`** 1 ครั้งเพื่อเริ่มฟังเสียงต้อนรับและนิยายตัวอย่าง
4. กด **`Ctrl + O`** (หรือลากไฟล์วางเต็มหน้าจอ) เพื่อเปิดไฟล์นิยาย `.txt` ของคุณเอง หรือก๊อปข้อความแล้วกด **`Ctrl + V`** เพื่อฟังทันที

### คีย์ลัด / Keyboard Shortcuts
* `Spacebar` : เล่น / หยุดชั่วคราว (Play / Pause)
* `←` / `→` : ย้อน / ข้ามทีละเฟรม 44 ตัวอักษร (Previous / Next Frame)
* `Shift + ←/→` : ย้อน / ข้ามทีละ 20 เฟรม (Jump 20 Frames)
* `↑` / `↓` : เพิ่ม / ลดความเร็วเสียงพูด (Speed Up / Down)
* `Ctrl + O` : เปิดไฟล์ `.txt` จากเครื่อง (Open Local File)
* `Ctrl + V` : วางข้อความจากคลิปบอร์ดแล้วอ่านทันที (Paste & Play)
* `H` : อ่านคู่มือปุ่มกดทั้งหมดออกเสียง (Speak Help Guide)
* `R` : อ่านรายงานความคืบหน้า % ออกเสียง (Speak Progress Status)
* `Home` : กลับไปเริ่มเฟรมที่ 1 (Restart)

*(หมายเหตุ: คุณภาพเสียงและภาษาที่อ่านได้ ขึ้นอยู่กับแพ็กเสียง Speech Voices ที่ติดตั้งอยู่ในระบบปฏิบัติการ Windows / Android / macOS / iOS ของผู้ใช้)*

---

## ข้อจำกัดความรับผิดชอบ / Disclaimer (AS-IS)

**ภาษาไทย:**
ซอฟต์แวร์นี้จัดทำขึ้นและเผยแพร่ในลักษณะ **"ตามสภาพที่เป็นอยู่" (AS IS)** เพื่อเป็นสาธารณประโยชน์และช่วยอำนวยความสะดวกในการเข้าถึงข้อมูลสำหรับผู้พิการทางสายตาและบุคคลทั่วไป ผู้พัฒนาไม่มีการรับประกันใดๆ ไม่ว่าโดยชัดแจ้งหรือโดยนัย รวมถึงความถูกต้องของเสียงสังเคราะห์ ความเข้ากันได้กับอุปกรณ์หรือเบราว์เซอร์ทั้งหมด และไม่รับผิดชอบต่อความเสียหายใดๆ ที่เกิดขึ้นจากการใช้งานซอฟต์แวร์นี้ ทั้งนี้ ซอฟต์แวร์ทำงานแบบออฟไลน์ภายในเครื่องผู้ใช้เท่านั้น ผู้ใช้งานต้องรับผิดชอบต่อสิทธิ์และลิขสิทธิ์ของไฟล์เนื้อหาที่นำมาเปิดใช้งานด้วยตนเอง

**English:**
THIS SOFTWARE IS PROVIDED **"AS IS"**, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE. THIS TOOL OPERATES STRICTLY OFFLINE ON THE USER'S LOCAL DEVICE; USERS ARE SOLELY RESPONSIBLE FOR ENSURING THEY HAVE THE LEGAL RIGHT TO ACCESS AND USE ANY CONTENT FILES LOADED INTO THE PLAYER.

---

## สัญญาอนุญาต / License (MIT License)

Copyright (c) 2026 TB2\0 Open-Source Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
