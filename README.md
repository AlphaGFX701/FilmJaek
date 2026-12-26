![Filmแจก เกมฟรีก่อนหมดเวลา](media/filmjaek.png)

<div align="center">

**[▶ ดูคลิปสาธิต 1.1.1](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.1.1/FilmJaek-1.1.1-Chrome.mp4)　 ·　[Chrome / Edge](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.1.1/FilmJaek-1.1.1-chromium.zip)　 ·　[Firefox](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.1.1/FilmJaek-1.1.1-firefox.zip)**

[คู่มือติดตั้ง](#install) · [หน้ารุ่น 1.1.1](https://github.com/AlphaGFX701/FilmJaek/releases/tag/v1.1.1) · [ความเป็นส่วนตัว](PRIVACY.md) · [แจ้งปัญหา](https://github.com/AlphaGFX701/FilmJaek/issues)

</div>

## เกมฟรีวันนี้ ดูได้ในหน้าเดียว

**Filmแจก 1.1.1** รวมเกมจาก Steam, Epic Games Store, GOG, IndieGala และ Prime Gaming ให้ดูได้ว่าเกมไหนกำลังแจก เกมไหนใกล้หมดเขต และรอบถัดไปเริ่มเมื่อไร เลือกเปิดเฉพาะร้านที่ใช้ได้ บางเกมต้องมีสมาชิก Prime ที่รองรับในภูมิภาคของคุณ

![หน้าหลัก Filmแจก 1.1.1 แสดงเกมจาก Epic Games ในวันทดสอบ](media/v1.1.1.png)

### ตั้งเตือนก่อนเกมหมดเขต

| อยากทำอะไร | วิธีใช้ |
| --- | --- |
| ดูเกมที่ยังรับได้ | เลือก **กำลังแจก** แล้วค้นชื่อหรือกรองตามร้าน |
| ดูเวลาเริ่มและสิ้นสุด | เปิด **ปฏิทิน** ดูเวลาไทยตามข้อมูลที่ร้านประกาศ |
| เตือนเฉพาะเกมโปรด | กด **ติดตาม** แล้วกดรูปกระดิ่ง เลือกเตือนก่อนหมดเขต 15 นาที, 1 ชั่วโมง, 6 ชั่วโมง หรือ 1 วัน |
| เพิ่มลง Google Calendar | กดรูปปฏิทินข้างเกม เลือกเวลา เปิดแบบร่าง แล้วกดบันทึกใน Google |
| ใช้ปฏิทินอื่น | เปิด **ติดตาม** แล้วกด **ส่งออก .ics** |
| จัดการการรับเกม | เปิด **ตั้งค่าการรับเกม** เลือกร้าน โหมด และรอบตรวจ |

ต้องเปิดเบราว์เซอร์ไว้สำหรับการแจ้งเตือน กิจกรรมที่บันทึกในปฏิทินภายนอกจะไม่เปลี่ยนตามร้านโดยอัตโนมัติ

<details>
<summary>ดูตัวอย่างแบบร่าง Google Calendar</summary>

![เลือกเวลาใน Filmแจก ก่อนเปิด Google Calendar](media/calendar-1.1.1.png)

</details>

### ความเป็นส่วนตัวใน 1.1.1

- ปุ่มรายงานเปิดฟอร์ม GitHub ของ Filmแจก โดยไม่แนบกิจกรรมหรือคัดลอกข้อมูลวินิจฉัย
- ซ่อนรหัสที่รอแลกและอีเมล Legacy Games บนหน้าจอ กดคัดลอกรหัสได้เอง ล้างข้อมูลนี้ได้ใน **ตั้งค่าการรับเกม → ข้อมูลส่วนตัวในเครื่อง** ควรสำรองรหัสก่อนลบ
- ตรวจโดเมนลิงก์เกมบนหน้าหลัก ตัดส่วนคำค้นและส่วนหลังเครื่องหมาย # จากลิงก์ที่แชร์หรือส่งเข้าปฏิทิน
- อัปเดตเครื่องมือบิลด์และไลบรารีเวลาใน Rust พร้อมตรวจข้อมูลส่วนตัวใน ZIP ก่อนแจก

<a id="install"></a>
## วิธีติดตั้ง 1.1.1

### Chrome และ Edge

1. [โหลด ZIP สำหรับ Chrome หรือ Edge](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.1.1/FilmJaek-1.1.1-chromium.zip) แล้วแตกไฟล์ไว้ในโฟลเดอร์ที่ไม่ย้ายหรือลบภายหลัง
2. เปิด `chrome://extensions` หรือ `edge://extensions` แล้วเปิด **โหมดนักพัฒนา**
3. กด **Load unpacked** แล้วเลือกโฟลเดอร์ที่มี `manifest.json` จากนั้นเปิดไอคอน **Filmแจก**

### Firefox

[โหลด ZIP สำหรับ Firefox](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.1.1/FilmJaek-1.1.1-firefox.zip) เปิด `about:debugging#/runtime/this-firefox` กด **Load Temporary Add-on** แล้วเลือกไฟล์ ZIP การติดตั้งชั่วคราวจะสิ้นสุดเมื่อปิด Firefox

> [!IMPORTANT]
> รุ่นนี้เริ่มในโหมด **ดูรายการเท่านั้น** การรับอัตโนมัติต้องเปิดเองและใช้บัญชีที่ล็อกอินในเว็บร้านค้า ร้านอาจขอให้ยืนยันตัวตนหรือ CAPTCHA การทดสอบรุ่นนี้ยังไม่ได้ยืนยันว่ารับเกมเข้าคลังสำเร็จ
>
> อัปเดตจาก ZIP รุ่นก่อนโดยแตกไฟล์ใหม่แทนไฟล์ส่วนขยายในโฟลเดอร์เดิม แล้วกด **Reload** ที่หน้าจัดการส่วนขยาย ตรวจว่าแสดงเวอร์ชัน 1.1.1

[ตรวจ SHA-256 ของไฟล์](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.1.1/FilmJaek-1.1.1-SHA256.txt)

## สำหรับนักพัฒนา

หน้าหลักใช้ Rust และ WebAssembly ส่วน TypeScript เชื่อมต่อ API ของเบราว์เซอร์ ดาวน์โหลดแพ็กเกจ **FilmJaek-1.1.1-source.zip** ใน Assets เพื่อดูโค้ดและวิธีบิลด์ครบชุด ไฟล์ Source code ที่ GitHub สร้างเองมีเฉพาะเนื้อหาในรีโปนี้

[ซอร์สที่ตรงกับรุ่น 1.1.1](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.1.1/FilmJaek-1.1.1-source.zip) · [GPL-3.0-only](https://github.com/AlphaGFX701/FilmJaek/blob/main/LICENSE) · พัฒนาต่อจาก [Free Game Claimer v4.3.3](https://github.com/spin311/epic-free-games-claim/tree/v4.3.3) โดย spin311 และผู้ร่วมพัฒนา
