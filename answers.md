# Lab L1 · แอป About me — Answers

## ผลการทดลอง Hot Reload (`r`) กับ Hot Restart (`R`)
- เมื่อกดปุ่ม Like 8 ครั้งจะได้ `Likes: 8` แล้วแก้ข้อความใน AppBar และกด `r` (Hot reload): ข้อความใน AppBar เปลี่ยนตามที่แก้ แต่ค่า `Likes: 8` ยังคงอยู่ เพราะ Hot reload อัปเดตโค้ดและ rebuild widget tree โดยยังรักษา State ของ `_HomePageState` ไว้ในหน่วยความจำ
- เมื่อกด `R` (Hot restart): แอปเริ่มต้นใหม่ตั้งแต่ `main()` ทำให้สร้าง State ใหม่และค่า `_likes` รีเซ็ตกลับเป็น `0`

## ตารางทดสอบ
| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
| :--- | :--- | :--- | :--- |
| Normal | เปิดแอป | title ไอคอน ชื่อ “Likes: 0” | แสดง AppBar ที่มีรหัส ไอคอน ชื่อจริง และข้อความ Likes: 0 พร้อมปุ่ม Like ตรงกลางจอ |
| Normal | กด Like หนึ่งครั้ง | "Likes: 1" | ตัวเลขเปลี่ยนเป็น Likes: 1 โดยไม่มี error |
| Boundary | กด Like เร็ว ๆ 20 ครั้ง | “Likes: 20” ไม่มี error | ตัวเลขเพิ่มขึ้นต่อเนื่องจนถึง Likes: 20 โดยไม่มี error |
| Boundary | หมุนจอเป็นแนวนอน | ยังอยู่กลางจอ ไม่ overflow | ข้อความและปุ่มยังอยู่ตรงกลางจอและไม่เกิด overflow |
| Reload | กด 8 ครั้ง แล้ว r แล้ว R | หลัง r ได้ 8 - หลัง R ได้ 0 | หลังจากกด r ข้อความที่แก้เปลี่ยนแต่ยังได้ Likes: 3 ส่วนหลังจากกด R แอปรีสตาร์ทและกลับเป็น Likes: 0 |
| Failure | ปิด emulator แล้ว flutter run | ข้อความว่า ไม่พบ device | แจ้งว่าไม่พบ device หรือปิด/ไม่เชื่อมต่อ emulator ทำให้รันบน emulator ไม่ได้ จึงสลับไปรันบน Chrome (flutter run -d chrome) แทน |

## Q1 - เครื่องมือ
- ปัญหาที่พบใน `flutter doctor`: ตอนแรกไม่พบตำแหน่ง Android SDK (`Unable to locate Android SDK`) และเมื่อชี้พาธ SDK แล้วพบว่าขาด `cmdline-tools component is missing` ทำให้รัน `flutter doctor --android-licenses` ไม่ได้ทันที รวมถึงเปิด Android emulator บนเครื่องติดข้อจำกัดด้านทรัพยากร/กราฟิก
- เครื่องมือและเอกสารที่ใช้แก้: ใช้ `flutter config --android-sdk` ชี้พาธ SDK, ใช้ Android Studio SDK Manager ติดตั้ง `Android SDK Command-line Tools (latest)`, รัน `flutter doctor --android-licenses` และใช้เบราว์เซอร์/อุปกรณ์ที่รองรับรันทดสอบโค้ดร่วมด้วย

## Q2 - Reload
- เมื่อ `Likes` เป็น 8 การกด `r` (Hot reload) จะคงค่า `Likes` ไว้ที่ 8 ส่วนการกด `R` (Hot restart) จะรีเซ็ตค่า `Likes` กลับเป็น 0
- เหตุผล: Hot reload เฉพาะ inject โค้ดที่เปลี่ยนและเรียก `build()` ใหม่ ทำให้ object ของ `State` (`_HomePageState`) ยังเก็บค่า `_likes` ไว้ได้ ส่วน Hot restart จะรีสตาร์ทแอปและสร้าง State ใหม่ทั้งหมดจึงเริ่มนับ `_likes` จาก 0 ใหม่

## Q3 - โค้ด และ Git
- ทำไม `_likes++` ต้องใช้ `setState`: การเปลี่ยนค่าตัวแปร `_likes` ใน `_HomePageState` เพียงอย่างเดียวไม่ทำให้ Flutter รู้ว่าต้องวาดหน้าจอใหม่ การเรียก `setState(() => _likes++)` จะแจ้ง framework ว่า state เปลี่ยนแล้ว เพื่อสั่งเรียก `build()` และอัปเดตข้อความ `Likes: $_likes` บนหน้าจอ
- ตัวอย่าง commit ที่เลือก: `Add like counter with setState` เปลี่ยน `HomePage` จาก `StatelessWidget` เป็น `StatefulWidget` เพิ่มตัวแปร `_likes` เมธอด `_like()` ที่เรียก `setState` และเพิ่มปุ่ม `FilledButton` ชื่อ `Like` พร้อมข้อความแสดงจำนวน Likes

## การใช้ AI
- ใช้ผู้ช่วย AI ช่วยแนะนำขั้นตอนการตั้งค่า SDK/เครื่องมือ แก้ error ระหว่างทำแล็บ วางโครงสร้างโค้ดแต่ละขั้น และร่างคำตอบเบื้องต้น จากนั้นนำมาทดสอบรันจริงและเรียบเรียงคำอธิบายเป็นของตัวเอง