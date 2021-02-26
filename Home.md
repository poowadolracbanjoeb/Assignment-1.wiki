การติดตั้ง Jenkins

1.ดาวโหลด jdk8

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/1.PNG)



2. ดาวโหลด Jenkins

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/2.PNG)



3.เมื่อโหลดเสร็จ ติดตั้งไฟล์ jdk8

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/3.PNG)



4.set path

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/4.PNG)



5.ตรวจสอบเวอร์ชั่น java

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/5.PNG)


6.ติดตั้ง Jenkins

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/6.PNG)


7.เมื่อติดตั้งเสร็จก็จะเค้าสู่โปรแกรม

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/7.PNG)

Jenkins สามารถ Pull code จาก GitHub ได้


1. สร้างโปรเจค

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/8.PNG)


2.ดึงโค้ดมาจากgit

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/9.PNG)


3.เมื่อสามารถ run ผ่านได้ จะเป็นสีน้ำเงิน

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/11.PNG)


Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ


1.สร้างโปรเจค python และดึงไฟล์ python.py จาก git มารันบน Jenkins

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/18.PNG)


2.ผลการ run

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/17.PNG)


Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้


1.สร้างโปรเจค robotframework และดึงไฟล์ test.robot จาก git มารันบน Jenkins

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/13.PNG)


2.สามารถ run ได้

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/16.PNG)


การติดตั้งและตั้งต่า Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้


1.เข้าตั้งค่า Plugin Manager และติดตั้ง robotframework

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/19.PNG)



2.ดูผลการทดสอบได้

![](https://github.com/poowadolracbanjoeb/Assignment-1/blob/main/image_jenkins/15.PNG)
