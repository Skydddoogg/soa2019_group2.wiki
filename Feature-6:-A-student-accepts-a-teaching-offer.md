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

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get offers|`GET /offers`|Offer|
---
* **Action:** ไปยังหน้ารายละเอียดข้อเสนอ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get offer detail|`GET /offers/offerdetail/:offerid`|Offer|
---
* **Action:** ตรวจสอบรายละเอียดข้อเสนอ

There is no event

---
* **Action:** ยืนยันการรับข้อเสนอ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get offers|`GET /offers`|Offer|
|Accept for a desired offer|`POST /tutorfindingpost/:postid/acceptoffer`|Tutor-Finding Post|
---
* **Action:** ดูข้อมูลติวเตอร์

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get tutor's information|`GET /tutor/:tutorid`|Tutor|
|Get all review messages for tutor|`GET /tutor/:tutorid/reviews`|Tutor Review|
---
* **Action:** ย้อนกลับไปหน้ารายละเอียดข้อเสนอ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get offer detail|`GET /offers/offerdetail/:offerid`|Offer|
---
* **Action:** ย้อนกลับไปหน้ารายการข้อเสนอ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get offers|`GET /offers`|Offer|
---
* **Action:** ตรวจสอบรายละเอียดข้อเสนอ

There is no event

---