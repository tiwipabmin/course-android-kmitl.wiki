Retrofit + OkHttp

Retrofit
- การทำงานบน Background Process

Background Process คือ เป็นกระบวนการที่ทำข้างหลัง ข้อดีทำอะไรไว้ด้านหลังได้ อัพโหลดระหว่างรัน ข้อเสีย ทำให้เปลืองแบต

Android เชื่อมต่อกับ Server จะได้ข้อมูลที่เป็น JSON
JSON จะมีตัวช่วยในการอ่านข้อมูล, อ่านง่าย Clean กว่า

Android Oreo ถ้าไม่ได้ใช้งานจะตัด Background Process
โหลดรูปจาก internet จะใช้ memory ที่สูงมาก

maven { url 'https://maven.google.com' } (เป็นการบอกว่าจะไปโหลด library จาก google มา)
allprojects {
    repositories {
        jcenter()
        mavenCentral()
        maven { url 'https://maven.google.com' }
    }
}

new version แนะนำให้ใช้ RecyclerView
