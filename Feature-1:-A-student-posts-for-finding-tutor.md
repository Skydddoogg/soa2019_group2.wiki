## **:scissors: Prototype**
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/A-student-posts-for-finding-tutor.png?raw=true)
## **:vertical_traffic_light: User Flow**
* ขั้นตอนที่ 1: ไปที่หน้าสร้างประกาศหาติวเตอร์
* ขั้นตอนที่ 2: กรอกฟอร์มสำหรับประกาศหาติวเตอร์
* ขั้นตอนที่ 3: โพสต์ประกาศ
* ขั้นตอนที่ 4: ยืนยันโพสต์
* ขั้นตอนที่ 5: หลังจากโพสต์ประกาศเสร็จแล้วจะกลับสู่หน้าหลัก
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/SOA-User-Flow.001.jpeg)
## **:zap: Services**
* `Tutor-Finding Post service`
   * **Database**: Firebase real-time database
      * Pros:
         * ข้อมูลเหมาะกับการเก็บแบบ JSON เนื่องจากไม่จำเป็นต้อง Unique ข้อมูล (Non-Primary Key) และ firebase สามารถเจนเป็น hash ให้อัตโนมัติ
      * Cons:
         * ไม่จำเป็นต้องใช้ความเร็วขนาด Real-time
* `Posting service`
   * **Database**: Firebase real-time database
      * Pros:
         * หากมีการแก้ไขโพสต์ จะทำให้คนที่กำลังดูเห็นความเปลี่ยนแปลงทันที
         * หากมีการรับงานสอนไปแล้ว ความที่เป็น real-time จะทำให้ไม่เกิดการรับงานซ้ำ (การกดแบบฟอร์มซ้ำ ยกตัวอย่างเช่น การจองตั๋วหนัง)
      * Cons:
         * รูปแบบข้อมูลของการโพสต์ไม่เหมาะกับการเก็บแบบ JSON
## **:scroll: Detailed Actions**
* **Action:** ไปที่หน้าสร้างประกาศหาติวเตอร์

   * **Descriptive view**
      * `Input`: ผู้เรียนที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: ฟอร์มกรอกข้อมูลสำหรับการสร้างประกาศหาติวเตอร์

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get tutor-finding form|`GET /findingtutorform`|Finding Post|-|-|
---
* **Action:** โพสต์ประกาศ

   * **Descriptive view**
      * `Input`: -
      * `Output`: กล่องข้อความแจ้งยืนยันการโพสต์ประกาศ

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get finding information|`GET /findingtutorform/:postid/information`|Finding Post|Post ID|ข้อมูลประกาศ|
---
* **Action:** ยืนยันการสร้างประกาศ

   * **Descriptive view**
      * `Input`: ผู้เรียนที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: ข้อมูลอีเมลและสถานะของผู้ใช้ (ผู้เรียน, ผู้สอน)

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Post a finding statement|`POST /findingtutorform/:postid/post`|Posting|Post ID|Success/Fail message|
|Get user's emain and status|`GET /student/:studentid/information`|Student|Student ID|ข้อมูลอีเมลและสถานะ|
---
* **Action:** กลับไปแก้ไขรายละเอียดประกาศ

   * **Descriptive view**
      * `Input`: ผู้เรียนที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: ฟอร์มกรอกข้อมูลสำหรับการสร้างประกาศหาติวเตอร์

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get tutor-finding form|`GET /findingtutorform`|Finding Post|-|-|
|Get finding information|`GET /findingtutorform/:postid/information`|Finding Post|Post ID|ข้อมูลประกาศ|
---
* **Action:** ยกเลิกการสร้างประกาศ

   * **Descriptive view**
      * `Input`: ผู้เรียนที่ทำการเข้าสู่ระบบแล้ว
      * `Output`: ข้อมูลอีเมลและสถานะของผู้ใช้ (ผู้เรียน, ผู้สอน)

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get user's emain and status|`GET /student/:studentid/information`|Student|Student ID|ข้อมูลอีเมลและสถานะ|
---