**วิธีการติดตั้ง Jenkins**

1. ดาวน์โหลด jdk-11.0.10

2. ดาวน์โหลด Jenkins.msi 
 
![50](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/1.png)

3. ทำการติดตั้ง จากนั้นกด Next ไปเรื่อยๆ

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/2.png)

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/3.png)

4. เลือก Run service as LocalSystem

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/4.png)


5. กด Test Port

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/5.png)

6. เลือก jdk-11.0.10

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/6.png)

กด Next

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/7.png)

7. กด Install

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/8.png)

8. กด Finish

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/9.png)

9. เข้าไปเอา password ตามที่อยู่ลิงค์สีแดง

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/10.png)

10. เลือกติดตั้ง Install suggested plugin

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/11.png)

11. รอการติดตั้ง Plugins

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/12.png) 

12. ตั้ง Username และ Password ที่ต้องการ 

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/13.png)

13. กด Save and Finish
![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/14.png)

14. กด start และสามารถเริ่มใช้งาน Jenkins ได้

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/15.png)


**(1) Jenkins สามารถ Pull code จาก GitHub ได้**

1. เข้ามาที่หน้าเว็บ jenkins แล้วทำการเลือก Create a Job

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/16.png)

2. ทำการสร้าง New Item โดยตั้งชื่อตามต้องการ และเลือกเป็น Freestyle project

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/17.png)

3. เข้าไปที่  Manage Jenkins ทำการ download  "Github pull request builder"

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/19.png)

4. หลังจากติดตั้งเสร็จกดไปที่ Configure 

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/18.png)

5. ไปที่ Source Code Management และเลือก Git จากนั้นทำการใส่ลิงค์ Repository URL ของ Github ของเรา และเพิ่ม credencial

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/20.png)

6. ใส่ username และ password  ของ Github เรา ลงไปในช่อง

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/21.png)

7. เมื่อ Configure เสร็จแล้ว กลับมาที่หน้าเริ่มต้น และกดคำสั่ง Build Now 

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/22.png)

8. สามารถเข้าไปดูผลการทำงานได้ที่ Console Output

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/23.png)

9. เมื่อเข้าดูใน Workspace ก็จะเห็นไฟล์ที่อยู่ภายใน Github ที่เราได้ใส่ไป

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/24.png)


**(2) Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ**

1. เข้าไปที่  Manage Jenkins ทำการ download  Python 

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/25.png)

2. สามารถตรวจสอบได้ว่าติดตั้งสำเร็จแล้ว

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/26.png)

3. ทำการสร้าง New Item โดยตั้งชื่อตามต้องการ โดยเลือกเป็น Freestyle project

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/36.PNG)

4. ไปที่ Configure แล้วมาที่ Build จากนั้นเลือก Execute Python script และใส่คำสั่ง test

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/29.png)

5. ไปที่ Build Now และสามารถดูผลการทำงานได้ที่ Console Output

**(3) Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้**

1. เข้าไปที่  Manage Jenkins ทำการ download  Robotframework

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/30.png)

2. ทำการสร้าง New Item โดยตั้งชื่อตามต้องการ โดยเลือกเป็น Freestyle project

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/31.png)

3. ทำการเชื่อมต่อกับ Github ดึง Script ที่เขียนไว้มาใช้งาน

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/32.png)

4. เลือก Publish Robot Framework Test Results เพื่อตั้งค่าผลลัพธ์

![](https://github.com/chanakanch/Assignment-1/blob/main/image_jenkins/34.png)

5. ไปที่ Build now และสามารถดูผลการทำงานได้ที่ Console Output
























