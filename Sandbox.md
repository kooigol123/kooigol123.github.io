# Sandbox

> **International Computer Security Day** — Keyword Study

## 1. Keyword ที่เลือก

- **Keyword:** `Sandbox`

---

## 2. นิยามตาม CISSP Glossary

จากเอกสาร [CISSP Glossary - Student Guide (ISC2)](https://www.isc2.org/certifications/cissp/cissp-student-glossary):

> "An isolated test environment that simulates the production environment but will not affect production components/data."

---

## 3. นิยามจากแหล่งอื่นที่น่าเชื่อถือ

จาก [NIST Computer Security Resource Center (CSRC) Glossary](https://csrc.nist.gov/glossary/term/sandbox):

- **CNSSI 4009-2022 / NIST SP 1800-21B:**
  > "A restricted, controlled execution environment that prevents potentially malicious software, such as mobile code, from accessing any system resources except those for which the software is authorized."

- **NIST SP 800-95:**
  > "A system that allows an untrusted application to run in a highly controlled environment where the application’s permissions are restricted to an essential set of computer permissions. In particular, an application in a sandbox is usually restricted from accessing the file system or the network. A widely used example of applications running inside a sandbox is a Java applet."

---

## 4. ภาพรวมการทำงานของ Sandbox

![Sandbox Isolation Architecture](Image/Sandbox.jpg)

---

## 5. คำแปลด้วย GenAI (อย่างน้อย 2 เครื่องมือ)

### เครื่องมือที่ 1: Gemini

- **คำแปลนิยาม CISSP Glossary:**
  > สภาพแวดล้อมทดสอบแบบแยกส่วนที่จำลองการทำงานของระบบจริง (Production) แต่จะไม่ส่งผลกระทบต่อองค์ประกอบหรือข้อมูลในระบบจริง

- **คำแปลนิยาม NIST CSRC Glossary (CNSSI 4009-2022):**
  > สภาพแวดล้อมการประมวลผลที่ถูกจำกัดและควบคุม เพื่อป้องกันไม่ให้ซอฟต์แวร์ที่อาจเป็นอันตราย (เช่น โค้ดที่ส่งมารันจากภายนอก) เข้าถึงทรัพยากรใดๆ ของระบบ นอกเหนือจากส่วนที่ซอฟต์แวร์นั้นได้รับอนุญาตเท่านั้น

### เครื่องมือที่ 2: Chatgpt

- **คำแปลนิยาม CISSP Glossary:**
  > สภาพแวดล้อมทดสอบที่แยกออกจากระบบจริง โดยจำลองสภาพแวดล้อมการทำงานจริง แต่ไม่ส่งผลกระทบต่อองค์ประกอบหรือข้อมูลในระบบจริง

- **คำแปลนิยาม NIST CSRC Glossary (CNSSI 4009-2022):**
  > สภาพแวดล้อมสำหรับการประมวลผลที่มีการจำกัดและควบคุม เพื่อป้องกันซอฟต์แวร์ที่อาจเป็นอันตราย เช่น โค้ดเคลื่อนที่ (Mobile Code) ไม่ให้เข้าถึงทรัพยากรของระบบ นอกเหนือจากสิทธิ์ที่ได้รับอนุญาต

---

## 6. ตัวอย่าง

- **การรันสคริปต์อัตโนมัติและโค้ดจาก AI Agent ในชีวิตทำงาน (Isolated Code Execution):**
  ในงานพัฒนาซอฟต์แวร์และระบบ Automation ยุคใหม่ที่ต้องรันสคริปต์จากภายนอกหรือให้ AI Agent สร้างและรันโค้ดอัตโนมัติ ระบบจะครอบการทำงานไว้ใน Sandbox (เช่น Container, MicroVM หรือ Windows Sandbox ที่จำกัดสิทธิ์การเข้าถึง File System และ Network) เพื่อป้องกันความเสียหายหากโค้ดทำงานผิดพลาดหรือถูกโจมตีแบบ Prompt Injection ไม่ให้สคริปต์ลบไฟล์สำคัญหรือดึงข้อมูลลับ (เช่น API Key และ Credential) ออกจากเครื่องหลักหรือเซิร์ฟเวอร์ Production ได้