## Intent (ซองจดหมาย) ส่งแบบ One Way
* ใช้ในการสื่อสาร ภายใน Android
* Explicit Intent
  ภายใน Application
  ยิงจาก MainActivity --> SecondActivity

ex. Intent intent = new Intent(Main.this, second.class);
startActivity(intent);

*  Implicit Intent
  ภายนอก Application เช่น ส่งไปหา Facebook, Youtube
  ยิงจาก ภายใน Application --> ภายนอก Application

* Extra คือ การเพิ่มข้อมูลและแนบข้อมูลไปกับ intent (เปรียบเสมือนข้อมูลที่เก็บไว้ในซองจดหมาย)
 intent.Extra(Keyword, Value);
 intent.Extra("xValue", x);

* Serializable
  เป็นการเพิ่มข้อมูลแบบ Object แล้วแนบไปกับ intent

  ข้อเสีย
  - กิน resource ค่อนข้างเยอะ

* Parcelable
  เหมือน Serializalbe แต่จะเขียนเรียงลำดับตามที่เรากำหนดไว้

**ส่วนเสริม** Android ใช้ Parcelable เนื่องจาก ถูกสร้างมาเพื่อใช้ใน Android ความเร็วจะต่างกัน 100 เท่า
ส่วน Serializable ถูกเขียนมาใช้สำหรับกับ Java แต่ Android ใช้ java เขียนดังนั้น จึงสามารถใช้ได้

### lab/lab04/SimpleMyDot
- แชร์หน้าจอโทรศัพท์ปัจจุบันขึ้น facebook