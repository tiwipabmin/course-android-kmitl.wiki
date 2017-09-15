# Fragment

* จัดการในส่วนของ layout ในโทรศัพท์ หรือ Taplad ที่หน้าจอต่างขนาดกัน
* เป็น View อย่างนึงที่มี life-circle ของตนเอง
* สามารถวางซ้อนทับกันได้หลาย Fragment ใน Activity เดียว
* ถูกเก็บใน Bundle จัดการเรื่อง Memory ได้ดีกว่า Activity เช่น Activity เมื่อเราเปิดมาทับกันหลายๆหน้า เป็น stack จะทำให้กิน memory ของเครื่องต้องปัดทิ้งถึงจะหาย แต่ fragment ซ้อนกันหลายๆหน้า ถ้าเปิด App อื่นขึ้นมามันจะปิดตัวเองให้แล้วเก็บ log ไว้ จะทำให้ไม่กิน memory
* getFragmentManager() เป็นของ Android ต้องรอ Update version
* getSupportFragmentManger() เป็นตัวที่เขาพัฒนาตลอดไม่ต้องรอ Update version android
* add() เป็นการนำ fragment ขึ้นไปทับกับ Framelayout ที่สร้างรอไว้อยู่แล้ว
* argument จะผูกกับ fragment ถ้า fragment ปิดตัว argument ยังเก็บอยุ่ในตัว bundle ถ้าเปิดมาใหม่ จะไปหา argument เดิม