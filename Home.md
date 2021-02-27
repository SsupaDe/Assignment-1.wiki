 # วิธีการติดตั้ง Jenkins และการตั้งค่า (Configuration)

   ### เพื่อให้ 
 - Jenkins สามารถ Pull code จาก GitHub ได้
 - Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ
 - Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้
 - การติดตั้งและตั้งต่า Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้


 **เริ่มจากการ download Jenkins window package กันเลยค่ะ**

 ก่อนอื่นให้เข้าไปในเว็บไซต์ [jenkins.io](https://jenkins.io/download/) เพื่อ download Jenkins window package จะมีให้เลือก versionตามรูปด้านล่างเลยค่ะ ↓

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/0.0.PNG" width="500"/><br> 

 ในส่วนของดิฉันจะเลือก Version ตามที่ได้ไฮไลต์ไว้เลยค่ะ เมื่อ download เสร็จแล้วจะได้ไฟล์ตามรูปด้านล่างค่ะ ↓ สามารถเก็บไฟล์ไว้ที่ไหนก็ได้เลยค่ะ

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/4.PNG" width="100"/><br> 

 **เมื่อได้ไฟล์มาแล้ว ลำดับต่อไปเริ่มติดตั้งกันเลยค่ะ**

 ไฟล์ที่เราได้มาเราจะนำมารันโดยใช้ Java ซึ่งสามารถทำที่ระบบปฏิบัติการใดก็ได้ ขอแค่มี Java ติดตั้งอยู่ในเครื่อง โดยคำสั่งที่เราใช้รันคือ

 `$ java -jar jenkins.war`

 เมื่อรันเสร็จแล้วเราจะได้ผลลัพธ์ดังรูปด้านล่างเลยค่ะ ↓
   - ### *** --Start port default ของ Jenkins จะใช้ :8080 หากเครื่องเรามีตัวอื่นที่ใช้ :8080 อยู่ จะ Start Jenkinsไม่ได้ค่ะ -- ***

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/pass1.PNG" width="500"/><br> 

 **ขั้นตอนต่อไป ให้เราเปิด Browser เข้าไปที่หน้า [localhost:8080](http://localhost:8080)**

 - กรอกรหัสที่ได้มาแล้วกด *Install suggested plugins* รอจนเสร็จจะขึ้นหน้าจอแบบด้านล่างค่ะ ↓

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/1.1.PNG" width="500"/><br>
 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/1.2.PNG" width="500"/><br>
 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/5.PNG" width="500"/><br>

 **ต่อไปเราจะเริ่มสร้าง Project กันค่ะ**
 - ก่อนอื่นเราจะทำการ Manage Jenkins ก่อนนะคะ เพื่อที่จะ Manage Plugins ด้วยดิฉันจะใช้แค่ 3 ตัว คือ Python,Robot,Github pull ตามรูปด้านล่างค่ะ ↓

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/Installplugins.PNG" width="500"/><br>
 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/InstallPython.PNG" width="500"/><br>
 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/InstallRGItpull.PNG" width="500"/><br>
 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/InstallRobotF.PNG" width="500"/><br>

 หลังจากนั้นเราจะ New Item เพื่อสร้าง Project ของเรานะคะ ตั้งชื่อ Project ได้ตามที่ต้องการเลยค่ะ เมื่อเสร็จแล้วจะได้ผลลัพธ์ตามรูปด้านล่างเลยค่ะ ↓

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/NewItem.PNG" width="500"/><br>

 เมื่อสร้างเสร็จแล้วเราจะ Pull code จาก GitHub โดยให้เราใส่ลิ้งค์ Repository ที่เราได้สร้างไว้ใน Github ลงไป ต่อมาตรง Credentials ให้ใส่ username-password ของ Github ลงไปค่ะ และช่อง Ref spec ให้ใส่ตามรูปเลยค่ะ ↓

 `+refs/pull/${ghprbPullId}/*:refs/remotes/origin/pr/${ghprbPullId}/*`

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/PullcodeGithub.PNG" width="500"/><br>

 ถัดมาให้ติ๊กช่องและใส่ Trigger pharse ตามรูปด้านล่างเลยค่ะ ↓

 `.*(re)?run tests.*`

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/PullcodeGithub2.PNG" width="500"/><br>
 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/PullcodeGithub3.PNG" width="500"/><br>

 ในการ test ไฟล์ robot กับ python นั้น ให้ทำการเขียนโค้ดไว้แล้ว push ขึ้นไปบน Repository เพื่อให้ตัว jenkins ดึงไฟล์ออกมา test ดังรูปด้านล่างค่ะ ↓

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/PullcodeGithub4.PNG" width="500"/><br>

 **output ที่ได้หลังจาก กด Build now จะอยู่ด้านล่างนะคะ ↓**

 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/ouputpullcode.PNG" width="500"/><br>
 <img src="https://github.com/SsupaDe/Assignment-1/blob/master/image_jenkins/ouputpullcode2.PNG" width="500"/><br>