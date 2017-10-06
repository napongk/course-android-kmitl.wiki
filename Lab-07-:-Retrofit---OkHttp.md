# Android Network Library
ในการใช้แอปพลิเคชั่นที่ต้องเชื่อมต่อเน็ตเวิร์ค ในแอนดรอยจะมีไลบรารีให้อยู่คือ HttpsURLConnection ที่มีให้อยุ่แล้ว

## Retrofit + OKHttp
เป็นไลบรารีเชื่อมต่อที่มีความสามารถที่มากกว่าไลบรารีเดิมที่มีอยู่โดยสามารถ 
- รันใน Backgroud Thread ได้
- สนับสนุน gson/jackson
- สนับสนุน RXJava
- สนับสนุน RestAPI

## JSON & GSON
การเก็บข้อมูลเป็น plain text สามารถเก็บได้เป็น json ก็ได้ หรือ xml ก็ได้ แต่ json จะเหมาะกว่า ซึ่ง json มาจาก java script object notation
- json สามารถเก็บเป็น object หรือ array ก็ได้
- ประหยัด Bandwidth กว่า xml
- อ่านง่ายกว่าเพราะ ไม่ใช้ tag เหมือน xml
- gson จะเล็กเหมาะกับ android

## การเชื่อมต่อ Retrofit
- นำโค้ด api ไปลงใน **build.gradle**
- สร้าง interface
- - สร้างString เก็บ URL ของ server retrofit
- - เพิ่ม @GET("getProfile") เป็นการเรียกโปรไฟล์ผ่าน @GET ด้วยการพิม getProfile เพิ่มลงใน URL
- - เพิ่ม method Call ข้างในเป็นการ @Query "user" ผ่านตัว argument ที่ใส่ลงไป 

### Glide
เป็น Third Party ไลบรารีที่ทำให้เชื่อมต่อรูปกับแอปในแอนดรอยได้

### Homework
android , nature , cartoon