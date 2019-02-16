## **:vertical_traffic_light: User Flow**
* ขั้นตอนที่ 1: ค้นหาผู้สอน
* ขั้นตอนที่ 2: เข้าไปยังหน้าโปลไฟล์ของผู้สอน
* ขั้นตอนที่ 3: กรอกข้อมูลรีวิว
* ขั้นตอนที่ 4: ยืนยันการรีวิว
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.004.jpeg?raw=true)
## **:zap: Services**
* `Tutor service`
   * **Database**: Firebase real-time database
* `Tutor Search service`
   * **Database**: Firebase real-time database
* `Tutor Review service`
   * **Database**: Firebase real-time database
* `Review Posting service`
   * **Database**: Firebase real-time database

## **:scroll: Detailed Actions**
* **Action:** ค้นหาผู้สอน
   * **Descriptive view**
      * `Input`: ตัวเลือกการกรองลิสต์ผู้สอน
      * `Output`: ผลลัพธ์การค้นหา (ลิสต์ผู้สอน)

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Search for tutor|`GET /searchtutor`|Tutor Search|Tutor Tags|รายชื่อติวเตอร์ตาม Tags|
---
* **Action:** ไปยังหน้าโปรไฟล์ของติวเตอร์
* **Action:** ค้นหาผู้สอน
   * **Descriptive view**
      * `Input`: ติวเตอร์ที่ถูกเลือก
      * `Output`: โปรไฟล์ของติวเตอร์

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get tutor's information|`GET /tutor/:tutorid`|Tutor|Tutor ID|ข้อมูลติวเตอร์|
|Get all review messages for tutor|`GET /tutor/:tutorid/reviews`|Tutor Review|Tutor ID|comments ที่ติวเตอร์ได้รับมา|
---
* **Action:** เขียนรีวิวให้ผู้สอน

There is no event

---
* **Action:** ยืนยันการรีวิว
   * **Descriptive view**
      * `Input`: -
      * `Output`: โปรไฟล์ของติวเตอร์ที่ถูกเลือกมาแล้ว

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Post a review message to tutor|`POST /review/:reviewid/post`|Review Posting|Review ID|Success/Fail message|
|Get tutor's information|`GET /tutor/:tutorid`|Tutor|Tutor ID|ข้อมูลติวเตอร์|
|Get all review messages for tutor|`GET /tutor/:turtorid/reviews`|Tutor Review|Tutor ID|comments ที่ติวเตอร์ได้รับมา|
---