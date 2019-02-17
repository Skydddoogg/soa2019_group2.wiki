## **:scissors: Prototype**
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/A%20student%20searches%20for%20tutors%201.png?raw=true)
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/A%20student%20searches%20for%20tutors.png?raw=true)
## **:vertical_traffic_light: User Flow**
* ขั้นตอนที่ 1: ค้นหาตามชื่อและตัวกรองที่ได้กำหนดลงไป
* ขั้นตอนที่ 2: เลือกติวเตอร์จากผลลัพธ์การค้นหาที่ปรากฏ
* ขั้นตอนที่ 3: ติดต่อติวเตอร์เพื่อสอบถามข้อมูลเพิ่มเติม
![](https://raw.githubusercontent.com/Skydddoogg/soa2019_group2/master/images/SOA-User-Flow.003.jpeg?raw=true)
## **:zap: Services**
* `Search service`
   * **Database**: Firebase real-time database
      * Pros:
         * รูปแบบข้อมูลที่ได้จากการ query สามารถนำไปใช้ต่อได้ง่าย
      * Cons:
         * เนื่องด้วยข้อจำกัดของ firebase การ search อาจทำได้ไม่มีประสิทธิภาพเท่าที่ควร
* `Tutor service`
   * **Database**: Firebase real-time database
      * Pros:
         * หากติวเตอร์มีการอัพเดทข้อมูล ผู้เรียนสามารถเห็นข้อมูลที่เปลี่ยนแปลงได้ทันที
      * Cons:
         * ต้องดึงข้อมูลติวเตอร์ทั้งหมด จึงทำให้เกิดความล่าช้าเนื่องจากข้อมูลมีขนาดใหญ่

## **:scroll: Detailed Actions**
* **Action:** ค้นหาตามชื่อและตัวกรองที่ได้กำหนดลงไป
   * **Descriptive view**
      * `Input`: ชื่อติวเตอร์, ตัวเลือกการกรองติวเตอร์
      * `Output`: ผลลัพธ์การค้นหา (ลิสต์ของติวเตอร์)

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Search|`GET /searchform/search`|Search|Tutor Name, Tutor Tags|List of Tutors|
---
* **Action:** เลือกติวเตอร์จากผลลัพธ์การค้นหาที่ปรากฏ
   * **Descriptive view**
      * `Input`: ติวเตอร์ที่ถูกเลือก
      * `Output`: โปรไฟล์ของติวเตอร์

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get a selected tutor's information|`GET /tutor/:tutorid/information`|Tutor|Tutor ID|Tutor Profile|
---
* **Action:** ติดต่อติวเตอร์เพื่อสอบถามข้อมูลเพิ่มเติม
   * **Descriptive view**
      * `Input`: ช่องทางการติดต่อกับ Tutor
      * `Output`: ข้อมูลการติดต่อกับ Tutor ของช่องทางที่เลือก

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|See tutor's contacts|`GET /tutor/:tutorid/information/contacts`|Tutor|Contact Type|Contact Information|
---
* **Action:** ยกเลิกการค้นหา

   There is no event.

---
* **Action:** ย้อนกลับไปค้นหาติวเตอร์ใหม่อีกครั้ง

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get search form|`GET /searchform`|Search|
---
* **Action:** ย้อนกลับไปเลือกติวเตอร์คนอื่นจากผลลัพธ์
   * **Descriptive view**
      * `Input`: ชื่อติวเตอร์, ตัวเลือกการกรองติวเตอร์
      * `Output`: ผลลัพธ์การค้นหา (ลิสต์ของติวเตอร์)

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Search|`GET /searchform/search`|Search|Tutor Name, Tutor Tags|List of Tutors|
---
* **Action:** ยกเลิกการติดต่อกับติวเตอร์
   * **Descriptive view**
      * `Input`: ติวเตอร์ที่ถูกเลือก
      * `Output`: โปรไฟล์ของติวเตอร์

   * **Technical view**

|Event|Endpoint URL|Service|Request|Response|
|-------------|:-------------:|:-------------:|:-------------:|:-------------:|
|Get a selected tutor's information|`GET /tutor/:tutorid/information`|Tutor|Tutor ID|Tutor Profile|
---