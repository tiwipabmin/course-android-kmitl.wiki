## GUI Architecture

* Event จะถูกเข้า queue ไว้ เมื่อเริ่ม Run Application (ผู้เขียนจะต้องจัด event ให้ดี)
* ถ้า layout ซ้อนกันเยอะ จะทำให้ process app ช้าเพราะใช้ resource เยอะมากเกินไป (layout ซ้อนกันห้ามเกิน 3 ชั้น)
* View เอาข้อมูลจาก model มาแสดงผล แต่ไม่สามารถตัดสินใจได้ว่า จะแสดงผลเมื่อไหร่? เปรียบเสมือนเครื่องคอมพิวเตอร์ มันจะเปิดเองไม่ได้ แต่ถ้าเรา กดปุ่ม (action จากผู้ใช้งาน หรือ event) 
* Controller จะเป็นผู้ดักจับ event ต่างๆ จากผู้ใช้งาน เมื่อมี event เกิดขึ้นจะส่งไปบอก view (ปัญหาในการทำคือ เรามักจะเอา mvc มาอยู่หน้าเดียวกัน)

    keypresses, taps, etc.            update        invalidate       redraw </br>
App ---------------------> Controller -------> Model ---------> View ------> App

* โครงสร้างของ View จะนำเสนอในรูปแบบของ tree ยิ่ง tree มันลึก จะแสดงผลช้า (เหตุผลที่ห้าม layout ซ้อนกันเยอะเกิน 3 ชั้น)
* SDK Manager จะมี Android SDK Location a.f.a Android Home
