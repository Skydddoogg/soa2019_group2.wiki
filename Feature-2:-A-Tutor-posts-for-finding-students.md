## **:vertical_traffic_light: User Flow**
* ขั้นตอนที่ 1: ไปที่หน้าสร้างประกาศหานักเรียน
* ขั้นตอนที่ 2: กรอกฟอร์มสำหรับประกาศหานักเรียน
* ขั้นตอนที่ 3: โพสต์ประกาศ
* ขั้นตอนที่ 4: ยืนยันโพสต์
* ขั้นตอนที่ 5: หลังจากโพสต์ประกาศเสร็จแล้วจะกลับสู่หน้าหลัก
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.002.jpeg?raw=true)
## **:zap: Services**
* `Learner-Finding Post service`
   * **Database**: Firebase real-time database
* `Posting service`
   * **Database**: Firebase real-time database
* `Tutor service`
   * **Database**: Firebase real-time database

## **:scroll: Detailed Actions**
* **Action:** ไปที่หน้าสร้างประกาศหาผู้เรียน
   * **Descriptive view**
      * `Input`: ติวเตอร์ที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: ฟอร์มกรอกข้อมูลสำหรับการสร้างประกาศหาผู้เรียน

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get learner-finding form|`GET /findinglearnerform`|Learner-Finding Post|-|-|
---
* **Action:** โพสต์ประกาศ
   * **Descriptive view**
      * `Input`: -
      * `Output`: กล่องข้อความแจ้งยืนยันการโพสต์ประกาศ

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get finding information|`GET /findinglearnerform/:postid/information`|Learner-Finding Post|Post ID|ข้อมูลประกาศ|
---
* **Action:** ยืนยันการสร้างประกาศ
   * **Descriptive view**
      * `Input`: ติวเตอร์ที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: ข้อมูลอีเมลและสถานะของผู้ใช้ (ผู้เรียน, ผู้สอน)

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Post a finding statement|`POST /findinglearnerform/:postid/post`|Posting|Post ID|Success/Fail message|
|Get user's emain and status|`GET /tutor/:tutorid/information`|Tutor|Tutor ID|ข้อมูลอีเมลและสถานะ|
---
* **Action:** กลับไปแก้ไขรายละเอียดประกาศ
   * **Descriptive view**
      * `Input`: ติวเตอร์ที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: ฟอร์มกรอกข้อมูลสำหรับการสร้างประกาศหาผู้เรียน

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get learner-finding form|`GET /findinglearnerform`|Learner-Finding Post|-|-|
|Get finding information|`GET /findinglearnerform/:postid/information`|Learner-Finding Post|Post ID|ข้อมูลประกาศ|
---
* **Action: ยกเลิกการสร้างประกาศ**

   * **Descriptive view**
      * `Input`: ติวเตอร์ที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: ข้อมูลอีเมลและสถานะของผู้ใช้ (ผู้เรียน, ผู้สอน)

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get user's emain and status|`GET /tutor/:tutorid/information`|Tutor|Tutor ID|ข้อมูลอีเมลและสถานะ|
---