## **:vertical_traffic_light: User Flow**
* Step 1: ไปที่หน้าสร้างประกาศหาติวเตอร์
* Step 2: กรอกฟอร์มสำหรับประกาศหาติวเตอร์
* Step 3: โพสต์ประกาศ
* Step 4: ยืนยันโพสต์
* Step 5: หลังจากโพสต์ประกาศเสร็จแล้วจะกลับสู่หน้าหลัก
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.001.jpeg)
## **:zap: Services**
* `Finding Post service`
   * **Database**: NoSQL
* `Posting service`
   * **Database**: NoSQL

## **:scroll: Detailed Actions**
* **Action:** ไปที่หน้าสร้างประกาศหาติวเตอร์

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get tutor-finding form|`GET /findingtutorform`|Finding Post|
---
* **Action:** โพสต์ประกาศ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get finding information|`GET /findingtutorform/findinginformation/:postid`|Finding Post|
---
* **Action:** ยืนยันการสร้างประกาศ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Post a finding statement|`POST /findingtutorform/findinginformation/:postid/post`|Posting|
---
* **Action:** กลับไปแก้ไขรายละเอียดประกาศ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get tutor-finding form|`GET /findingtutorform`|Finding Post|
|Get finding information|`GET /findingtutorform/findinginformation/:postid`|Finding Post|
---
* **Action:** ยกเลิกการสร้างประกาศ

   There is no event.

---