## **:vertical_traffic_light: User Flow**
* Step 1: ไปที่หน้าสร้างประกาศหาติวเตอร์
* Step 2: กรอกฟอร์มสำหรับประกาศหาติวเตอร์
* Step 3: โพสต์ประกาศ
* Step 4: ยืนยันโพสต์
* Step 5: หลังจากโพสต์ประกาศเสร็จแล้วจะกลับสู่หน้าหลัก
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.001.jpeg)
## **:scroll: Detailed Actions**
* **Action:** ไปที่หน้าสร้างประกาศหาติวเตอร์

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get tutor-finding form|`GET /findingtutorform`|Finding Form|NoSQL|
---
* **Action:** โพสต์ประกาศ

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get finding information|`GET /findingtutorform/findinginformation`|Finding Information|NoSQL|
---
* **Action:** ยืนยันการสร้างประกาศ

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Post a finding statement|`POST /findingtutorform/findinginformation/post`|Posting|NoSQL|
---
* **Action:** กลับไปแก้ไขรายละเอียดประกาศ

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get tutor-finding form|`GET /findingtutorform`|Finding Form|NoSQL|
|Get finding information|`GET /findingtutorform/findinginformation`|Finding Information|NoSQL|
---
* **Action:** ยกเลิกการสร้างประกาศ

   There is no event.

---