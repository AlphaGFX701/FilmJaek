![Filmแจก เกมฟรีก่อนหมดเวลา](media/filmjaek.png)

<div align="center">

**[▶ ดูคลิปสาธิต 1.0.1](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.0.1/FilmJaek-1.0.1-Chrome.mp4)　 ·　[Chrome / Edge](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.0.1/FilmJaek-1.0.1-chromium.zip)　 ·　[Firefox](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.0.1/FilmJaek-1.0.1-firefox.zip)**

[คู่มือติดตั้ง](#install) · [หน้ารุ่น 1.0.1](https://github.com/AlphaGFX701/FilmJaek/releases/tag/v1.0.1) · [ความเป็นส่วนตัว](PRIVACY.md) · [แจ้งปัญหา](https://github.com/AlphaGFX701/FilmJaek/issues)

</div>

## เกมไหนแจกอยู่ เกมไหนใกล้หมดเวลา

**Filmแจก** รวมรายการจาก Steam, Epic Games Store, GOG, IndieGala และ Prime Gaming ให้เช็กจากหน้าเดียว เลือกเปิดเฉพาะร้านที่ใช้ได้ Prime Gaming ต้องมีสมาชิกที่รองรับในภูมิภาคของคุณ

![หน้าจอ Filmแจก 1.0.1 ใน Chromium](media/v1.0.1.png)

| อยากทำอะไร | เปิดเมนูไหน |
| --- | --- |
| หาเกมที่เปิดรับอยู่ | **เรดาร์เกมแจก** แล้วค้นชื่อเกมหรือเลือกร้าน |
| ดูเกมรอบถัดไป | **เร็ว ๆ นี้** แสดงเกมที่ร้านประกาศไว้ |
| เช็กเกมที่เหลือเวลาไม่เกิน 24 ชั่วโมง | **ใกล้หมดเขต** แสดงเฉพาะเกมที่ทราบเวลา |
| เก็บเกมไว้เตือนตัวเอง | กด **ติดตาม** แล้วส่งออกไฟล์ `.ics` จาก **เกมที่ติดตาม** |
| ตรวจรอบการทำงาน | **ตั้งค่าการรับเกม** แล้วเลือกความถี่และร้าน |

<a id="install"></a>
## วิธีติดตั้ง 1.0.1

### Chrome และ Edge

1. [โหลด ZIP สำหรับ Chrome หรือ Edge](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.0.1/FilmJaek-1.0.1-chromium.zip) แล้วแตกไฟล์ไว้ในโฟลเดอร์ที่ไม่ย้ายหรือลบภายหลัง
2. เปิด `chrome://extensions` หรือ `edge://extensions` แล้วเปิด **โหมดนักพัฒนา**
3. กด **Load unpacked** แล้วเลือกโฟลเดอร์ที่มี `manifest.json` จากนั้นเปิดไอคอน **Filmแจก**

### Firefox

[โหลด ZIP สำหรับ Firefox](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.0.1/FilmJaek-1.0.1-firefox.zip) เปิด `about:debugging#/runtime/this-firefox` กด **Load Temporary Add-on** แล้วเลือกไฟล์ ZIP การติดตั้งชั่วคราวจะสิ้นสุดเมื่อปิด Firefox

> [!IMPORTANT]
> รุ่นนี้เริ่มในโหมด **ดูรายการเท่านั้น** การรับอัตโนมัติต้องเปิดเองและใช้บัญชีที่ล็อกอินในเว็บร้านค้า ร้านอาจขอให้ยืนยันตัวตนหรือ CAPTCHA การทดสอบรุ่นนี้ยังไม่ได้ยืนยันว่ารับเกมเข้าคลังสำเร็จ
>
> หากต้องการแจ้งปัญหา ให้เปิด [Issues ของ Filmแจก](https://github.com/AlphaGFX701/FilmJaek/issues) โดยตรง ปุ่มรายงานเดิมใน Chrome อาจแนบข้อมูลสถานะและกิจกรรมไปกับลิงก์ GitHub ของโครงการต้นฉบับ โปรดอย่าโพสต์รหัสแลกเกม ข้อมูลบัญชี หรือคุกกี้

## สำหรับนักพัฒนา

หน้าหลักใช้ Rust และ WebAssembly ส่วน TypeScript เชื่อมต่อ API ของเบราว์เซอร์ ดาวน์โหลดแพ็กเกจ **FilmJaek-1.0.1-source.zip** ใน Assets เพื่อดูโค้ดและวิธีบิลด์ครบชุด ไฟล์ Source code ที่ GitHub สร้างเองมีเฉพาะเนื้อหาในรีโปนี้

[ซอร์สที่ตรงกับรุ่น 1.0.1](https://github.com/AlphaGFX701/FilmJaek/releases/download/v1.0.1/FilmJaek-1.0.1-source.zip) · [GPL-3.0-only](https://github.com/AlphaGFX701/FilmJaek/blob/main/LICENSE) · พัฒนาต่อจาก [Free Game Claimer v4.3.3](https://github.com/spin311/epic-free-games-claim/tree/v4.3.3) โดย spin311 และผู้ร่วมพัฒนา
