## **:vertical_traffic_light: User Flow**
* Step 1: ค้นหาผู้สอน
* Step 2: เข้าไปยังหน้าโปลไฟล์ของผู้สอน
* Step 3: กรอกข้อมูลรีวิว
* Step 4: ยืนยันการรีวิว
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.004.jpeg?raw=true)
## **:scroll: Detailed Actions**
* **Action:** ค้นหาผู้สอน

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Search for tutor|`GET /searchtutor`|Tutor Search|NoSQL|
---
* **Action:** ไปยังหน้าโปรไฟล์ของติวเตอร์

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get tutor's information|`GET /tutor`|Tutor|NoSQL|
|Get all review messages for tutor|`GET /tutor/reviews`|Tutor Review|NoSQL|
---
* **Action:** เขียนรีวิวให้ผู้สอน

There is no event

---
* **Action:** ยืนยันการรีวิว

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get tutor's information|`GET /tutor`|Tutor|NoSQL|
|Get all review messages for tutor|`GET /tutor/reviews`|Tutor Review|NoSQL|
---