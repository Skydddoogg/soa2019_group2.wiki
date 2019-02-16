## **:vertical_traffic_light: User Flow**
* ขั้นตอนที่ 1: ค้นหาผู้สอน
* ขั้นตอนที่ 2: เข้าไปยังหน้าโปลไฟล์ของผู้สอน
* ขั้นตอนที่ 3: กรอกข้อมูลรีวิว
* ขั้นตอนที่ 4: ยืนยันการรีวิว
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.004.jpeg?raw=true)
## **:zap: Services**
* `Tutor service`
   * **Database**: NoSQL
* `Tutor Search service`
   * **Database**: NoSQL
* `Tutor Review service`
   * **Database**: NoSQL
* `Review Posting service`
   * **Database**: NoSQL

## **:scroll: Detailed Actions**
* **Action:** ค้นหาผู้สอน

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Search for tutor|`GET /searchtutor`|Tutor Search|
---
* **Action:** ไปยังหน้าโปรไฟล์ของติวเตอร์

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get tutor's information|`GET /tutor/:tutorid`|Tutor|
|Get all review messages for tutor|`GET /tutor/:tutorid/reviews`|Tutor Review|
---
* **Action:** เขียนรีวิวให้ผู้สอน

There is no event

---
* **Action:** ยืนยันการรีวิว

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Post a review message to tutor|`POST /review/:reviewid/post`|Review Posting|
|Get tutor's information|`GET /tutor/:tutorid`|Tutor|
|Get all review messages for tutor|`GET /tutor/:turtorid/reviews`|Tutor Review|
---