## **:vertical_traffic_light: User Flow**
* Step 1: ไปที่หน้ารายการข้อเสนอเพื่อดูข้อเสนอทั้งหมดที่เข้ามา
* Step 2: เลือกข้อเสนอที่ต้องการดูรายละเอียด
* Step 3: ดูข้อมูลของติวเตอร์ที่เป็นผู้ยื่นข้อเสนอ
* Step 4: กดยืนยันการรับข้อเสนอ
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.006.jpeg)
## **:scroll: Detailed Actions**
* **Action:** ไปที่หน้ารายการข้อเสนอ

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get offers|`GET /offers`|Offer|NoSQL|
---
* **Action:** ไปยังหน้ารายละเอียดข้อเสนอ

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get offer detail|`GET /offers/offerdetail`|Offer|NoSQL|
---
* **Action:** ตรวจสอบรายละเอียดข้อเสนอ

There is no event

---
* **Action:** ยืนยันการรับข้อเสนอ

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get offers|`GET /offers`|Offer|NoSQL|
|Accept for a desired offer|`POST /tutorfindingpost/acceptoffer`|Tutor-Finding Post|SQL|
---
* **Action:** ดูข้อมูลติวเตอร์

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get tutor's information|`GET /tutor`|Tutor|NoSQL|
|Get all review messages for tutor|`GET /tutor/reviews`|Tutor Review|NoSQL|
---
* **Action:** ย้อนกลับไปหน้ารายละเอียดข้อเสนอ

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get offer detail|`GET /offers/offerdetail`|Offer|NoSQL|
---
* **Action:** ย้อนกลับไปหน้ารายการข้อเสนอ

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get offers|`GET /offers`|Offer|NoSQL|
---
* **Action:** ตรวจสอบรายละเอียดข้อเสนอ

There is no event

---