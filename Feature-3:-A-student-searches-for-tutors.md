## **:scissors: Prototype**
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/A%20student%20searches%20for%20tutors%201.png?raw=true)
![](https://github.com/Skydddoogg/soa2019_group2/blob/master/images/A%20student%20searches%20for%20tutors.png?raw=true)
## **:vertical_traffic_light: User Flow**
* ขั้นตอนที่ 1: เข้าไปยังหน้าสำหรับค้นหาติวเตอร์
* ขั้นตอนที่ 2: ค้นหาตามชื่อและตัวกรองที่ได้กำหนดลงไป
* ขั้นตอนที่ 3: เลือกติวเตอร์จากผลลัพธ์การค้นหาที่ปรากฏ
* ขั้นตอนที่ 4: ติดต่อติวเตอร์เพื่อสอบถามข้อมูลเพิ่มเติม
![](https://raw.githubusercontent.com/Skydddoogg/soa2019_group2/master/images/SOA-User-Flow.003.jpeg?raw=true)
## **:zap: Services**
* `Search service`
   * **Database**: NoSQL
* `Tutor service`
   * **Database**: NoSQL

## **:scroll: Detailed Actions**
* **Action:** เข้าไปยังหน้าสำหรับค้นหาติวเตอร์

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get search form|`GET /searchform`|Search|
---
* **Action:** ค้นหาตามชื่อและตัวกรองที่ได้กำหนดลงไป

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Search|`GET /searchform/search`|Search|
---
* **Action:** เลือกติวเตอร์จากผลลัพธ์การค้นหาที่ปรากฏ

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get a selected tutor's information|`GET /tutor/:tutorid/information`|Tutor|
---
* **Action:** ติดต่อติวเตอร์เพื่อสอบถามข้อมูลเพิ่มเติม

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|See tutor's contacts|`GET /tutor/:tutorid/information/contacts`|Tutor|
---
* **Action:** ยกเลิกการค้นหา

   There is no event.

---
* **Action:** ย้อนกลับไปค้นหาติวเตอร์ใหม่อีกครั้ง

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get search form|`GET /searchform`|Search|
---
* **Action:** ย้อนกลับไปเลือกติวเตอร์คนอื่นจากผลลัพธ์

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Search|`GET /searchform/search`|Search|
---
* **Action:** ยกเลิกการติดต่อกับติวเตอร์

|Event|Endpoint URL|Service|
|-------------|:-------------:|:-------------:|
|Get a selected tutor's information|`GET /tutor/:tutorid/information`|Tutor|
---