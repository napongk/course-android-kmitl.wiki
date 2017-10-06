## File ที่ต้องรู้จัก
* Mainactivity.java : จุดเริ่มการทำงานของ App เมื่อทำการ build หรือ run app ระบบจะทำการ Launches instance ของ Activity และ Layout ต่างๆที่นี่
* activity_main.xml : xml เป็นตัวสร้างหน้าตา UI สำหรับการสร้างครั้งแรกAndroid จะทำการสร้าง TextView Element ด้วยข้อความ “Hello world!” 
* AndroidManifest.xml : manifest file จะอธิบายพื้นฐานของ App และจัดการในแต่ละส่วนเช่น icon, permission, meta data ต่างๆ
* build.gradle.java : แต่ละ module จะต้องมี build.gradle file แต่ละ module มีได้file เดียว ต่อจากนี้จะใช้ build.gradle ใน การ configure Gradle tools สำหรับ compile และ build app
* *Gradle  เวอร์ชั่นต้องตรงกับเวอร์ชั่นโปรแกรม

## Layout
มี 3 แบบ
- Linear Layout
- Relative Layout
- Constraint Layout

Layout สามารถเลือกได้ว่า

- match_parent = กำหนดให้ตรงกับขนาดหน้าจอ

สามารถกระจาย Layout ได้
โดย android:layout_weight

layout_weight เป็นเหมือนการแบ่งอัตราส่วน layout ของview นั้น เราสามารถกำหนดสัดส่วนรวมได้ด้วยการใช้ layout_weightSum
