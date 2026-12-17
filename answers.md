# Lab L3 · answers.md (TH)

ชื่อ-สกุล: ไชยภัทร อ่อนวันนา
รหัสนักศึกษา: 67103150
ลิงก์ repo: https://github.com/Gamechaiphat/lab03-register

## Q1 · Requirement → โค้ด
[เขียนเอง]

## Q2 · Event flow
[เขียนเอง]

## Q3 · ลำดับการตรวจและค่าขอบ
[เขียนเอง]

## ตารางทดสอบ
ทดสอบบน Android emulator (Pixel, API 36) ทีละแถว และ `flutter test` ผ่านทั้งหมด (`00:02 +13: All tests passed!`)

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | “Required” ใต้ทั้ง 4 ช่อง ไม่มี SnackBar ตัวนับยังเป็น “Registered: 0” |
| AC2 | Name “  Nok  ” ช่องอื่นถูก | SnackBar “Registered: Nok (6612345)” | SnackBar “Registered: Nok (6612345)” (ตัดช่องว่างหน้า-หลังแล้ว) ตัวนับเป็น 1 |
| AC3 | Student ID “66a2345” | “Digits only” | “Digits only” ใต้ช่อง Student ID ไม่มี SnackBar |
| AC3 | Student ID “661234” (6 หลัก) | “Must be 7–10 digits” | “Must be 7–10 digits” ไม่มี SnackBar |
| AC4 | Email “nok@mail” | “Invalid email” | “Invalid email” ใต้ช่อง Email ไม่มี SnackBar |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า | ทั้ง 0 และ 9 ขึ้น “Must be 1–8” ตัวนับยังเป็น 0 |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | ทั้ง 1 และ 8 ผ่าน ได้ SnackBar “Registered: Nok (6612345)” |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1” | SnackBar “Registered: Nok Srisuk (6612345)” ทุกช่องว่าง ตัวนับ “Registered: 1” (ภาพ S2) |

## การใช้ AI
ใช้ Claude (Claude Code) ช่วยเขียนโค้ด lib/validators.dart และ lib/main.dart ตามสไลด์ Lab T3 ขั้นที่ 1–5 ช่วยรัน flutter test ช่วยทดสอบ AC1–AC6 บน emulator เพื่อเก็บผลจริงในตาราง และช่วยแคปภาพ S1/S2
