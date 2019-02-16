## **:vertical_traffic_light: User Flow**
* ขั้นตอนที่ 1: ไปที่หน้ารายการข้อเสนอเพื่อดูข้อเสนอทั้งหมดที่เข้ามา
* ขั้นตอนที่ 2: เลือกข้อเสนอที่ต้องการดูรายละเอียด
* ขั้นตอนที่ 3: ดูข้อมูลของติวเตอร์ที่เป็นผู้ยื่นข้อเสนอ
* ขั้นตอนที่ 4: กดยืนยันการรับข้อเสนอ
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.006.jpeg)
## **:zap: Services**
* `Offer service`
   * **Database**: Firebase real-time database
* `Tutor-Finding Post service`
   * **Database**: Firebase real-time database
* `Tutor Review service`
   * **Database**: Firebase real-time database
* `Tutor service`
   * **Database**: Firebase real-time database

## **:scroll: Detailed Actions**
* **Action:** ไปที่หน้ารายการข้อเสนอ
   * **Descriptive view**
      * `Input`: ผู้เรียนที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: รายการข้อเสนอที่ได้รับ

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get offers|`GET /offers/:studentid`|Offer|Student ID|รายการข้อเสนอ|
---
* **Action:** ไปยังหน้ารายละเอียดข้อเสนอ
   * **Descriptive view**
      * `Input`: ข้อเสนอที่ถูกเลือก
      * `Output`: รายละเอียดข้อเสนอ

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get offer detail|`GET /offers/:studentid/offerdetail/:offerid`|Offer|Offer ID และ Student ID|ข้อมูลข้อเสนอ|
---
* **Action:** ตรวจสอบรายละเอียดข้อเสนอ

There is no event

---
* **Action:** ยืนยันการรับข้อเสนอ
   * **Descriptive view**
      * `Input`: ข้อเสนอที่ถูกเลือก
      * `Output`: กล่องข้อความแจ้งการยืนยันที่จะรับข้อเสนอ

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get offers|`GET /offers/:studentid`|Offer|Student ID|รายการข้อเสนอ|
|Accept for a desired offer|`POST /tutorfindingpost/:postid/acceptoffer`|Tutor-Finding Post|Post ID|Success/Fail message|
---
* **Action:** ดูข้อมูลติวเตอร์
   * **Descriptive view**
      * `Input`: ข้อเสนอที่ถูกเลือก
      * `Output`: โปรไฟล์ของติวเตอร์

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get tutor's information|`GET /tutor/:tutorid`|Tutor|Tutor ID|ข้อมูลของติวเตอร์|
|Get all review messages for tutor|`GET /tutor/:tutorid/reviews`|Tutor Review|Tutor ID|comments ที่ติวเตอร์ได้มา|
---
* **Action:** ย้อนกลับไปหน้ารายละเอียดข้อเสนอ
   * **Descriptive view**
      * `Input`: ข้อเสนอที่ถูกเลือกมาแล้ว
      * `Output`: รายละเอียดข้อเสนอ

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get offer detail|`GET /offers/:studentid/offerdetail/:offerid`|Offer|Offer ID และ Student ID|ข้อมูลข้อเสนอ|
---
* **Action:** ย้อนกลับไปหน้ารายการข้อเสนอ
   * **Descriptive view**
      * `Input`: ผู้เรียนที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: รายการข้อเสนอที่ได้รับ

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get offers|`GET /offers/:studentid`|Offer|Student ID|รายการข้อเสนอ|
---
* **Action:** ตรวจสอบรายละเอียดข้อเสนอ

There is no event

---