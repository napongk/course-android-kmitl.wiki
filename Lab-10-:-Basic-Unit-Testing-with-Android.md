# Mobile Testing with Android 
แอนดรอยจะมีเครื่องมือสำหรับการทดสอบให้อยู่แล้วดังนี้
- UI Testing
- UI-less Testing
- Unit Testing
- Espresso / UI Automator
- Instrumentation test
- JUnit + Mockito(อันนี้ไม่มีให้)

# JaCoCo - Java Code Coverage
เป็น Library เอาไว้ทดสอบความครอบคลุมของโค้ดว่าโค้ดที่เราเขียนไปทำงานบรรทัดไหนบ้าง ผ่านส่วนไหนบ้าง
เราสามารถรันคำสั่งทดสอบได้ผ่าน Terminal ของ android studio
```
./gradlew fullCoverageReport
```
สามารถไปดูผลการทดสอบได้ใน
```
app/reports/jacoco/fullCoverageReport/html
```

# Unit Testing
เราสามารถเขียน Test case เพื่อทดสอบให้มีความ Code Coverage โดยสามารถเพิ่ม Test ได้ใน
```
app/test/java
```
โดยโค้ดข้างในตามใจเราโดยเพิ่ม **@Test**

ซึ่งการเทสนั้นวิธีการเทสมีมากมายมากให้เลือกใช้ เราสามารถดูรายการการเทสได้ด้วยคำสั่ง
```
./gradlew tasks
```

ตัวอย่างการเทส
```
./gradlew testDebugUnitTest
```

ซึ่งสามารถดู report ได้ด้วยนะจ๊ะ
