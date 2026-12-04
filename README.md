
# 🚀 Dayflow HRMS | Smart Human Resource Management System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Flask-Backend-black?style=for-the-badge&logo=flask" />
  <img src="https://img.shields.io/badge/SQLite-Database-blue?style=for-the-badge&logo=sqlite" />
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge" />
</p>

<p align="center">
  <b>✨ Simplifying HR Operations. Empowering People. Transforming Workplaces. ✨</b>
</p>

---

## 🌟 About The Project

**Dayflow HRMS** is a modern and centralized Human Resource Management System designed to digitalize and simplify everyday HR activities.

From employee management to attendance tracking, task assignment, leave approvals, payroll information, and organizational announcements, Dayflow brings essential HR operations together in one platform.

Built with **Python Flask, SQLite3, HTML5, CSS3, JavaScript, and Jinja2**, Dayflow delivers a user-friendly experience with a modern Glassmorphism-inspired interface.

🎯 **Our Mission:** To reduce manual HR processes, improve workplace productivity, and make employee management smarter and more efficient.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 👥 Employee Management | Manage employee profiles and department information |
| 🔐 Authentication | Login, registration, and session management |
| ⏰ Attendance Tracking | Digital Clock IN and Clock OUT |
| 📋 Task Management | Create, assign, and track employee tasks |
| 🏖️ Leave Management | Submit, approve, and reject leave requests |
| 💰 Payroll Management | Access employee salary information |
| 📊 Analytics Dashboard | Visualize attendance-related information |
| 📢 Announcements | Share important organizational updates |
| 🛡️ Access Control | Restrict access to protected application pages |

---

## 🖥️ Application Modules

### 👥 1. Employee Management
- Centralized employee information.
- Department and role management.
- Employee profile records.

### 🔐 2. Authentication & Security
- User login and registration.
- Session-based authentication.
- Protected application routes.
- Role-based access control.

### ⏰ 3. Attendance Management
- Employee Clock IN and Clock OUT.
- Daily attendance records.
- Check-in and check-out timestamps.
- Duplicate clock-in prevention.

### 📋 4. Task Management
- Create and assign tasks.
- Set task deadlines.
- Track task progress.
- Monitor task completion.

### 🏖️ 5. Leave Management
- Submit leave applications.
- Track leave request status.
- Admin approval and rejection.
- Maintain leave records.

### 💰 6. Payroll Management
- Employee salary information.
- Centralized payroll view.
- Salary-related records.

### 📊 7. Analytics Dashboard
- Attendance statistics.
- Employee attendance information.
- Interactive chart visualization.

### 📢 8. Announcements
- Publish organizational notices.
- Share company updates.
- Display announcements on the dashboard.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Backend Programming |
| ⚡ Flask | Web Application Framework |
| 🗄️ SQLite3 | Database Management |
| 🌐 HTML5 | Frontend Structure |
| 🎨 CSS3 | UI Styling |
| ✨ JavaScript | Interactive Elements |
| 🧩 Jinja2 | Dynamic Template Rendering |
| 📊 Chart.js | Data Visualization |

---

## 🏗️ System Architecture

Dayflow HRMS follows a multi-tier architecture.

```text
          👤 USER
             |
             ▼
    ┌─────────────────────┐
    │ PRESENTATION LAYER  │
    │ HTML5 + CSS3 + JS   │
    │ Jinja2 Templates    │
    └──────────┬──────────┘
               |
               ▼
    ┌─────────────────────┐
    │ APPLICATION LAYER   │
    │ Python + Flask      │
    │ Authentication      │
    │ Business Logic      │
    │ CRUD Operations     │
    └──────────┬──────────┘
               |
               ▼
    ┌─────────────────────┐
    │ DATABASE LAYER      │
    │ SQLite3             │
    │ Users               │
    │ Attendance          │
    │ Tasks               │
    │ Leaves              │
    │ Announcements       │
    └─────────────────────┘
```

---

## 🔄 Application Workflow

```text
          🚀 START
              |
              ▼
       🔐 USER LOGIN
              |
              ▼
       ✅ AUTHENTICATION
              |
              ▼
        📊 DASHBOARD
              |
       ┌──────┴──────┐
       ▼             ▼
   👨‍💼 ADMIN      👨‍💻 EMPLOYEE
       |             |
       ▼             ▼
  Manage Users    Attendance
  Assign Tasks    View Tasks
  Approve Leave   Request Leave
  View Analytics  View Payroll
       |             |
       └──────┬──────┘
              |
              ▼
       🗄️ SQLITE DATABASE
              |
              ▼
       📊 UPDATED DATA
```

---

## 🗄️ Database Structure

The application uses SQLite3 for storing and managing HR-related information.

### Main Database Tables

| Table | Purpose |
|---|---|
| 👤 users | Employee and user details |
| ⏰ attendance | Daily attendance records |
| 📋 tasks | Task assignments and status |
| 🏖️ leaves | Employee leave requests |
| 📢 announcements | Organizational announcements |

### 🔗 Database Relationships

```text
                  USERS
                    |
       ┌────────────┼────────────┐
       |            |            |
       ▼            ▼            ▼
   ATTENDANCE     TASKS        LEAVES
       |            |            |
       └────────────┴────────────┘
                    |
                 USERS.ID
```

---

## 🔒 Security Features

- 🔐 Session-based authentication.
- 🛡️ Protected routes.
- 👤 Role-based authorization.
- 🚫 Duplicate username prevention.
- ⏰ Duplicate attendance prevention.
- 🧹 Session cleanup during logout.
- 🗄️ Database constraints and relationships.

**Production Note:** Secure password hashing, environment-based secret keys, HTTPS, and additional security validation should be configured before production deployment.

---

## 📁 Project Structure

```text
Dayflow-HRMS/
│
├── 📄 app.py
├── 🗄️ database.db
├── 📄 README.md
├── 📦 dayflow.zip
│
├── 📄 base.html
├── 📄 login.html
├── 📄 dashboard.html
├── 📄 attendance.html
├── 📄 leave.html
└── 📄 payroll.html
```

---

## ⚙️ Installation & Setup

Follow these steps to run Dayflow HRMS locally.

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Suji865/Dayflow-HR-Copilot.git
```

### 2️⃣ Navigate to the Project Folder

```bash
cd Dayflow-HR-Copilot
```

### 3️⃣ Create a Virtual Environment

```bash
python -m venv venv
```

### 4️⃣ Activate Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 5️⃣ Install Flask

```bash
pip install flask
```

### 6️⃣ Run the Application

```bash
python app.py
```

### 7️⃣ Open in Browser

```text
http://127.0.0.1:5000/
```

🎉 Congratulations! Dayflow HRMS is ready to run locally.

---

## 🧪 Testing

The following scenarios can be tested:

- ✅ Valid and invalid login.
- ✅ User registration.
- ✅ Duplicate username validation.
- ✅ Attendance Clock IN and Clock OUT.
- ✅ Duplicate attendance prevention.
- ✅ Task creation and assignment.
- ✅ Leave request submission.
- ✅ Leave approval and rejection.
- ✅ Payroll information display.
- ✅ Protected route validation.
- ✅ Logout and session cleanup.

---

## 🚀 Future Enhancements

We aim to make Dayflow HRMS more intelligent and powerful with:

- 🤖 AI-powered HR Assistant.
- 📧 Automated email notifications.
- 📱 Dedicated mobile application.
- 📄 Automated payslip generation.
- 📊 Advanced employee analytics.
- 📅 Integrated holiday calendar.
- 🔔 Real-time notifications.
- ☁️ Cloud database integration.
- 📈 Employee performance prediction.

---

## 💡 Why Dayflow HRMS?

Traditional HR operations often depend on spreadsheets, paperwork, and disconnected systems.

Dayflow aims to bring these activities together through:

- ⚡ Faster HR operations.
- 📊 Better data visibility.
- 👥 Improved employee management.
- 🔐 Organized access management.
- ⏰ Simplified attendance tracking.
- 📋 Structured task management.
- 🏖️ Transparent leave workflows.

**One Platform. Multiple HR Operations. Smarter Workforce Management.**

---

## 👨‍💻 Project Information

| Category | Details |
|---|---|
| Project Name | Dayflow HRMS |
| Project Type | Human Resource Management System |
| Repository | Suji865/Dayflow-HR-Copilot |
| Backend | Python Flask |
| Database | SQLite3 |
| Frontend | HTML, CSS, JavaScript |
| Architecture | Multi-Tier Architecture |

---

## 🌈 Conclusion

Dayflow HRMS is designed to make human resource management simpler, smarter, and more organized.

By integrating essential HR functionalities into one centralized platform, it helps reduce repetitive manual activities and improves the overall employee management experience.

We believe that better HR management starts with better technology.

<p align="center">
  <b>🚀 DAYFLOW HRMS</b><br>
  <i>Making Every Workday Flow Better! 💙</i>
</p>

---

<p align="center">
  ⭐ If you find this project interesting, don't forget to star the repository!<br>
  💙 Thank you for visiting Dayflow HRMS!
</p>
