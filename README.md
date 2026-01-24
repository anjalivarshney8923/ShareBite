# 🍽️ ShareBite

ShareBite is a web-based food sharing platform designed to reduce food waste by connecting food donors with NGOs and people in need. The platform enables users to list surplus food, NGOs to request food, and admins to manage verification, listings, and notifications efficiently.

---

## 🚀 Features

### 👤 User
- Register & login
- Add food listings with expiry details
- Edit or delete food listings
- Receive notifications
- View NGO interactions

### 🏢 NGO
- NGO registration & profile management
- View available food listings
- Request food from donors
- Notification system for approvals and updates

### 🛠️ Admin
- Admin dashboard
- Verify users & NGOs
- Manage food expiry
- View platform statistics
- Manage notifications

---

## 🧑‍💻 Tech Stack

| Layer        | Technology |
|-------------|------------|
| Frontend    | JSP, HTML, CSS, JavaScript |
| Backend     | Java, Servlets |
| Database    | MySQL |
| Server      | Apache Tomcat |
| Architecture| MVC Pattern |

---
## 🗂️ Project Structure

ShareBite/
│── src/
│ ├── main/
│ │ ├── java/
│ │ │ └── com/net/
│ │ │ ├── bean/
│ │ │ ├── dao/
│ │ │ └── servlet/
│ │ ├── webapp/
│ │ │ ├── admin/
│ │ │ ├── css/
│ │ │ ├── js/
│ │ │ └── *.jsp
│── notifications_table.sql
│── pom.xml
│── README.md

yaml
Copy code

---

## ⚙️ Setup Instructions

1. Clone the repository
   ```bash
   git clone https://github.com/anjalivarshney8923/ShareBite.git
Import project into Eclipse / IntelliJ

Configure Apache Tomcat

Create MySQL database and import SQL files

Update DB credentials in your DAO classes

Run the project on Tomcat server

