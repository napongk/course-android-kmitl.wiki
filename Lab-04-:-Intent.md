# INTENT
ตัวที่จัดการ Activity จากหน้านึง ไปอีก Activity อีกหน้านึงได้ โดยข้อมูลเหมือนเดิม
*  Explicit Intent ย้ายจากหน้า Activity ไปอีก Activity ภายในappเดียวกัน
*  Implicit Intent ย้ายจากหน้า Activity ไปอีก Activity ที่อยู่คนละ app

# Intent Use
* ไม่ควรใช้ startActivity() ในทุกๆหน้าเพราะจะทำให้เกิดการทับซ้อนของ Activity เพราะมันคือการเริ่มactivity ใหม่เรื่อยๆ ทำให้เกิดปัญหา memory leak ควรใช้ finish() เมื่อทำงานหน้านั้นเสร็จแทน
* สามารถใช้ Extra ในการส่งค่าระหว่างหน้า Activity ได้
* Tips!
** บางหน้าที่ใช้เสร็จในครั้งเดียว เช่น หน้า Login ควรใส่ finish() เอาไว้เพื่อปิดหน้านั้นไปเลย ไม่ต้องกลับมาอีกครั้ง

# Sending Object
* Serializable ไว้ใช้ในการส่ง Object โดยจะทำการคัดลอกทั้ง Object มาใช้ได้เลย ทำงานด้วยการใช้ Key กับ Value
* Parcelable ไว้ใช้ในการส่ง Object แต่ไม่ได้คัดลอกทั้ง Object แต่เป็นการส่งค่าที่ออกมาเป็นลำดับขั้น เหมาะกับการส่งค่าข้าม Activity ใน android
