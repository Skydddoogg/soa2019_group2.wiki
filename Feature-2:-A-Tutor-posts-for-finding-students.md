## **:vertical_traffic_light: User Flow**
* Step 1: ไปที่หน้าสร้างประกาศหานักเรียน
* Step 2: กรอกฟอร์มสำหรับประกาศหานักเรียน
* Step 3: โพสต์ประกาศ
* Step 4: ยืนยันโพสต์
* Step 5: หลังจากโพสต์ประกาศเสร็จแล้วจะกลับสู่หน้าหลัก
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.002.jpeg?raw=true)
## **:zap: Services**
* `Finding Post service`
   * **Database**: NoSQL
* `Posting service`
   * **Database**: NoSQL

## **:scroll: Detailed Actions**
* **Action:** ไปที่หน้าสร้างประกาศหาผู้เรียน

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get learner-finding form|`GET /findinglearnerform`|Finding Form|
---
* **Action:** โพสต์ประกาศ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get finding information|`GET /findinglearnerform/information/:id`|Finding Information|
---
* **Action:** ยืนยันการสร้างประกาศ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Post a finding statement|`POST /findinglearnerform/information/:id/post`|Posting|
---
* **Action:** กลับไปแก้ไขรายละเอียดประกาศ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get learner-finding form|`GET /findinglearnerform`|Finding Form|
|Get finding information|`GET /findinglearnerform/information/:id`|Finding Information|
---
* **Action: ยกเลิกการสร้างประกาศ**

   There is no event.

---