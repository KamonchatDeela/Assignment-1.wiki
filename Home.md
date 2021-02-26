### Welcome to the Assignment-1 wiki!
1. Jenkins ทำงานได้หากมี Java ภายในเครื่องอยู่แล้ว หากยังไม่มีให้ทำการติดตั้ง Java version ที่ 8 หรือ 11 ก่อน
2. ทำการดาวน์โหลด Jenkins ใน https://www.jenkins.io/download/ แล้ว Download Jenkins เลือก Generic Java package (.war)

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/image_jenkins/13.PNG|width=500px]]

3. ทำการติดตั้ง Jenkins โดยใช้คำสั่ง java -jar jenkins.war

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/image_jenkins/1.PNG|width=500px]]

4. เมื่อติดตั้ง Jenkins ได้แล้วให้เปิดหน้า Broser ไปที่ http://localhost:8080 แล้วทำการกรอกรหัส โดยทำารคัดลอกรหัสจากผลลัพธ์ในหน้า commandline ได้เลย

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/image_jenkins/3.png|width=500px]]

5. ทำการ Install suggested plugins ได้เลย

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/image_jenkins/4.PNG|width=500px]]

6. เมื่อติดตั้งเสร็จแล้วให้ทำการสร้าง user name และตั้ง password ของเราเอง

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/image_jenkins/5.png|width=500px]]

7. ติดตั้ง plugin ในการ pull code โดยเข้าไปใน Plugin Manager กด Avaliable แล้วพิมพ์คำว่า github pull เลือก Github Pull Request Builder แล้วทำการ Install without restart

8. ทำการใส่ URL ของ github ที่เราต้องการ pull เข้ามาใน Jenkins ในส่วนของ Source Code Management 

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/robotframework/01.PNG|width=500px]] 

9. เมื่อกด Save แล้ว ทำการ build หากสำเร็จจะขึ้นไฟสีฟ้าดังนี้

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/image_jenkins/14.PNG|width=500px]]

และเมื่อกดดูผลลัพธ์ที่ได้ใน #1 จะเป็นดังนี้

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/robotframework/02.PNG|width=500px]]

10. ทำการ install plugins robot framework

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/image_jenkins/16.PNG|width=500px]]

11. ทำการ Compile code ที่เขียนด้วยภาษา Python และตั้งค่าการทำงานของ robot framework บน Jengins 

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/image_jenkins/20.PNG|width=500px]]
     
12. ผลลัพธ์ที่ได้จากการทดสอบ

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/robotframework/04.PNG|width=500px]]

[[https://github.com/KamonchatDeela/Assignment-1/blob/master/image_jenkins/18.PNG|width=500px]]
