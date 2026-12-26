# [ Let's Collab ] งานกลุ่ม

## สมาชิกในกลุ่ม

| Name | User บน Linux | GitHub Pages |
| --- | --- | --- |
| Anupat Sombatsri | anupat | [kooigol123.github.io/Lets-Collab](https://kooigol123.github.io/Lets-Collab) |
| Saheedan Todtan | saheedan | [TNNIIx48.github.io/Lets-Collab](https://TNNIIx48.github.io/Lets-Collab) |

## สรุปตามเกณฑ์

| เกณฑ์ | สิ่งที่ทำ | หลักฐาน |
| --- | --- | --- |
| ssh มาอยู่ร่วมกัน | ตรวจสอบด้วยคำสั่ง who | หัวข้อที่ 1 |
| ssh มาจากต่างแอป/ระบบ | PowerShell, PuTTY และ Termius | หัวข้อที่ 2 |
| user ที่สร้างขึ้นมาเอง | สร้าง user saheedan และ anupat | หัวข้อที่ 3 |

---

## 1. ssh มาอยู่ร่วมกัน

ใช้คำสั่ง who เพื่อดูผู้ใช้ทั้งหมดที่กำลังเชื่อมต่ออยู่ในเครื่องเดียวกัน

![ผลลัพธ์คำสั่ง who](Image\Lets-Collab\collab_allwho.png)

---

## 2. ssh มาจากต่างแอป/ระบบ

| ระบบ | แอปที่ใช้ |
| --- | --- |
| Windows | PowerShell |
| Windows | PuTTY |
| Android | Termius (ผ่าน hotspot) |

### 2.1 Windows: PowerShell

![ssh ผ่าน PowerShell](Image\Lets-Collab\collab_powershell.png)

### 2.2 Windows: PuTTY

![ssh ผ่าน PuTTY](Image\Lets-Collab\collab_putty.png)

### 2.3 Android,ios : Termius

เชื่อมต่อผ่าน hotspot

**ข้อมูล gateway ของเครือข่าย Android**

![ข้อมูล gateway เมื่อใช้ hotspot](Image\Lets-Collab\collab_gateway.png)

**หน้าจอ ssh บนมือถือ Ios**

![ssh ผ่าน Termius บน Android](Image\Lets-Collab\collab_iphone.jpg)

---

## 3. user ที่สร้างขึ้นมาเอง

สร้าง user เป็นชื่อของสมาชิกแต่ละคน ได้แก่ saheedan และ anupat

![การสร้าง user saheedan และ anupat](Image\Lets-Collab\collab_adduser.png)