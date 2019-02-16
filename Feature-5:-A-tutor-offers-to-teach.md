## **:scissors: Prototype**
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/A%20tutor%20offers%20to%20teach1.png?raw=true)
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/A%20tutor%20offers%20to%20teach2.png?raw=true)
## **:vertical_traffic_light: User Flow**
* ขั้นตอนที่ 1 : ไปที่หน้านักเรียนประกาศหาผู้สอน
* ขั้นตอนที่ 2 : ไปหน้าค้นหานักเรียน
* ขั้นตอนที่ 3 : แสดงผลลัพธ์จากตัวกรองที่กรอกไป
* ขั้นตอนที่ 4 : เลือกเสนอการสอนให้กับนักเรียนที่ต้องการ
* ขั้นตอนที่ 5 : ยืนยันข้อความเสนอการสอน


<img width="1010" alt="screen shot 2562-02-04 at 00 27 42" src="https://user-images.githubusercontent.com/20952619/52180053-0df30c80-2814-11e9-83c7-9a852585e161.png">


## **:zap: Services**
* `Search student service`
   * **Database**: Firebase real-time database
* `Student service`
   * **Database**: Firebase real-time database
* `Offer service`
   * **Database**: Firebase real-time database


## **:scroll: Detailed Actions**
* **Action:** ไปที่หน้านักเรียนประกาศหาผู้สอน

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get student posts|`GET /studentposts`|Student|
---
* **Action:** ไปหน้าค้นหานักเรียน

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get search student form|`GET /searchstudent`|Search student service|
---
* **Action:** ไปหน้าค้นหานักเรียน

There is no event

---
* **Action:** แสดงผลลัพธ์จากตัวกรองที่กรอกไป

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get search result|`GET /studentsearch/searchresult`|Search student service|
---

* **Action:** เปลี่ยนตัวกรองที่กรอกไปใหม่

There is no event

---
* **Action:** เลือกเสนอการสอนให้กับนักเรียน

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get teaching offer|`GET /offers/:studentId/teachingoffer`|Offer|
---
* **Action:** ยกเลิกข้อความเสนอการสอน

There is no event

---
* **Action:** ยืนยันข้อความเสนอการสอน

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get student posts|`GET /studentposts`|Student|
---