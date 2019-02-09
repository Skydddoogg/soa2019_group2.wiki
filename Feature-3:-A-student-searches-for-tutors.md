## **:vertical_traffic_light: User Flow**
* Step 1: เข้าไปยังหน้าสำหรับค้นหาติวเตอร์
* Step 2: ค้นหาตามชื่อและตัวกรองที่ได้กำหนดลงไป
* Step 3: เลือกติวเตอร์จากผลลัพธ์การค้นหาที่ปรากฏ
* Step 4: ติดต่อติวเตอร์เพื่อสอบถามข้อมูลเพิ่มเติม
![](https://raw.githubusercontent.com/Skydddoogg/soa2019_group2/master/images/SOA-User-Flow.003.jpeg?raw=true)
## **:scroll: Detailed Actions**
* **Action:** เข้าไปยังหน้าสำหรับค้นหาติวเตอร์

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get tutor-searching form|`GET /searchingtutorform`|Searching Form|NoSQL|
---
* **Action:** ค้นหาตามชื่อและตัวกรองที่ได้กำหนดลงไป

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get searching information|`GET /searchingtutorform/searchinginformation`|Searching Information|NoSQL|
---
* **Action:** เลือกติวเตอร์จากผลลัพธ์การค้นหาที่ปรากฏ

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get a selected tutor information|`GET /findinglearnerform/searchinginformation/tutorinformation`|Get Tutor Information|NoSQL|
---
* **Action:** ติดต่อติวเตอร์เพื่อสอบถามข้อมูลเพิ่มเติม

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Contact a selected tutor|`GET /findinglearnerform/searchinginformation/tutorinformation/contact`|Contact|NoSQL|
---
* **Action:** ยกเลิกการค้นหา

   There is no event.

---
* **Action:** ย้อนกลับไปค้นหาติวเตอร์ใหม่อีกครั้ง

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get tutor-searching form|`GET /searchingtutorform`|Searching Form|NoSQL|
---
* **Action:** ย้อนกลับไปเลือกติวเตอร์คนอื่นจากผลลัพธ์

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get searching information|`GET /searchingtutorform/searchinginformation`|Searching Information|NoSQL|
---
* **Action:** ยกเลิกการติดต่อกับติวเตอร์

|Event|Endpoint URL|Service|Database|
|-------------|:-------------:|:-------------:|:-------------:|
|Get a selected tutor information|`GET /findinglearnerform/searchinginformation/tutorinformation`|Get Tutor Information|NoSQL|
---