# 📋 Task Manager RESTful API

![Node.js](https://img.shields.io/badge/Node.js-v26.15.0-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-REST_API-000000?style=for-the-badge&logo=express&logoColor=white)
![Git](https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white)

โปรเจกต์พัฒนา **RESTful API** พื้นฐานสำหรับจัดการรายการงาน (Task Manager) ด้วย **Node.js** และ **Express** เพื่อฝึกปฏิบัติการใช้งานระบบควบคุมเวอร์ชัน (Git & GitHub) และเตรียมความพร้อมสำหรับต่อยอดสู่ Docker และ CI/CD

---

## 👨‍🎓 ข้อมูลผู้พัฒนา (Author)

* **ชื่อผู้พัฒนา:** Waris
* **รหัสนิสิต:** `6840203068`
* **รายวิชา:** `01204223` การฝึกปฏิบัติทางวิศวกรรมคอมพิวเตอร์ (Computer Engineering Practicum)
* **สถาบัน:** ภาควิชาวิศวกรรมไฟฟ้าและคอมพิวเตอร์ มหาวิทยาลัยเกษตรศาสตร์ วิทยาเขตเฉลิมพระเกียรติ จังหวัดสกลนคร

---

## 🛠️ เทคโนโลยีที่ใช้ (Tech Stack)

* **Runtime:** Node.js
* **Framework:** Express.js
* **Data Storage:** In-Memory Array (สำหรับ Lab 03 ก่อนเชื่อมต่อฐานข้อมูลจริงใน Lab 04)
* **Version Control:** Git & GitHub (Feature Branch Workflow)

---

## 📂 โครงสร้างโปรเจกต์ (Project Structure)

```text
cpe-practicum-app/
├── node_modules/       # ไลบรารีของ Node.js (ไม่ถูกอัปโหลดขึ้น Git)
├── .gitignore          # ไฟล์กำหนดรายการยกเว้นสำหรับ Git
├── package.json        # ข้อมูลโปรเจกต์และ Dependencies
├── package-lock.json   # ล็อกเวอร์ชันของแพ็กเกจ
├── server.js           # ซอร์สโค้ดหลักของ Express RESTful API
└── README.md           # เอกสารอธิบายโปรเจกต์
```

---

## 🚀 วิธีการติดตั้งและรันโปรเจกต์ (Getting Started)

1. **โคลนโปรเจกต์ลงเครื่อง (Clone Repository):**
   ```bash
   git clone [https://github.com/](https://github.com/)<GitHub_Username>/cpe-practicum-app.git
   cd cpe-practicum-app
   ```

2. **ติดตั้ง Dependencies:**
   ```bash
   npm install
   ```

3. **เริ่มต้นการทำงานของเซิร์ฟเวอร์:**
   ```bash
   node server.js
   ```
   เซิร์ฟเวอร์จะพร้อมทำงานที่ `http://localhost:3000`

---

## 📡 คู่มือการใช้งาน API (API Endpoints)

| Method | Endpoint | คำอธิบาย | Status Code |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | ตรวจสอบสถานะการทำงานของเซิร์ฟเวอร์และรหัสนิสิต | `200 OK` |
| `GET` | `/api/tasks` | ดึงรายการงานทั้งหมด | `200 OK` |
| `POST` | `/api/tasks` | เพิ่มรายการงานใหม่ (ส่งข้อมูล JSON `{ "title": "..." }`) | `201 Created` / `400 Bad Request` |
| `DELETE` | `/api/tasks/:id` | ลบรายการงานตามหมายเลข `id` | `200 OK` / `404 Not Found` |

### ตัวอย่างการทดสอบด้วย `curl`

* **ตรวจสอบสถานะเซิร์ฟเวอร์:**
  ```bash
  curl -i http://localhost:3000/api/health
  ```
* **เพิ่มรายการงานใหม่:**
  ```bash
  curl -i -X POST http://localhost:3000/api/tasks \
    -H "Content-Type: application/json" \
    -d '{"title":"Learn Docker"}'
  ```
* **ลบรายการงานตาม ID:**
  ```bash
  curl -i -X DELETE http://localhost:3000/api/tasks/1
  ```

---

## 🌿 โครงสร้างการทำงานร่วมกับ Git (Git Workflow)

* `main` — เก็บซอร์สโค้ดหลักที่ผ่านการทดสอบและพร้อมใช้งาน
* `feature/delete-task` — Branch แยกสำหรับพัฒนาและทดสอบฟีเจอร์ลบรายการงานก่อน Merge กลับเข้าสู่ `main`
