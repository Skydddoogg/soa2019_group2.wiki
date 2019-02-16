## **:vertical_traffic_light: User Flow**
* ขั้นตอนที่ 1: ไปที่หน้าสร้างประกาศหานักเรียน
* ขั้นตอนที่ 2: กรอกฟอร์มสำหรับประกาศหานักเรียน
* ขั้นตอนที่ 3: โพสต์ประกาศ
* ขั้นตอนที่ 4: ยืนยันโพสต์
* ขั้นตอนที่ 5: หลังจากโพสต์ประกาศเสร็จแล้วจะกลับสู่หน้าหลัก
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.002.jpeg?raw=true)
## **:zap: Services**
* `Learner-Finding Post service`
   * **Database**: NoSQL
* `Posting service`
   * **Database**: NoSQL

## **:scroll: Detailed Actions**
* **Action:** ไปที่หน้าสร้างประกาศหาผู้เรียน
   * **Descriptive view**
      * `Input`: ผู้เรียนที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: ฟอร์มกรอกข้อมูลสำหรับการสร้างประกาศหาติวเตอร์

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get learner-finding form|`GET /findinglearnerform`|Learner-Finding Post|||
---
* **Action:** โพสต์ประกาศ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get finding information|`GET /findinglearnerform/:postid/information`|Learner-Finding Post|
---
* **Action:** ยืนยันการสร้างประกาศ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Post a finding statement|`POST /findinglearnerform/:postid/post`|Posting|
---
* **Action:** กลับไปแก้ไขรายละเอียดประกาศ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get learner-finding form|`GET /findinglearnerform`|Learner-Finding Post|
|Get finding information|`GET /findinglearnerform/:postid/information`|Learner-Finding Post|
---
* **Action: ยกเลิกการสร้างประกาศ**

   There is no event.

---