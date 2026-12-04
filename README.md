# 🌈 Pre Edu Kids

### An Interactive Early Childhood Learning Platform

[![Live Website](https://img.shields.io/badge/Live%20Website-Visit%20Now-0ea5e9?style=for-the-badge)](https://preedukids.ct.ws/)
[![PHP](https://img.shields.io/badge/PHP-Backend-777BB4?style=flat&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## 📌 Overview

**Pre Edu Kids** is a web-based educational platform designed to make early childhood learning interactive, enjoyable, and engaging for children aged 0–5.

The platform provides a collection of educational activities, creative tools, storytelling content, and interactive games. Parents can register, manage their children's profiles, and monitor learning activities through a personalized dashboard.

The project aims to combine entertainment with early learning through a simple, child-friendly digital environment.

## 🌐 Live Application

**Website:** https://preedukids.ct.ws/

The application is hosted on InfinityFree, while this repository maintains the project's source code.
<img width="1900" height="873" alt="image" src="https://github.com/user-attachments/assets/6ac97e0e-5857-481a-95a7-3917ff733de8" />



## ✨ Key Features

### 👨‍👩‍👧 Parent Account Management
- Parent registration and login.
- Account-based child management.
- Session-based authentication.

### 👶 Child Dashboard
- Personalized child dashboard.
- Child profile information.
- Screen-time information.
- Star-based learning progress.

### 🎯 Daily Challenges
- Interactive daily learning activities.
- Activities involving colors, animals, shapes, numbers, and music.
- Challenge completion tracking.
- Star rewards for completed challenges.

### 🎨 Creative Drawing
- Interactive drawing canvas.
- Color selection and drawing tools.
- A creative space for children to explore their imagination.

### 📚 Storytelling
- Bengali children's stories.
- Embedded video storytelling.
- Child-friendly presentation.

### 🎮 Educational Games
- Color matching activities.
- Animal sound learning games.
- Interactive learning experiences.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend interactions |
| PHP | Backend development |
| MySQL | Database management |
| Bootstrap 5 | Responsive UI components |
| AJAX / Fetch API | Frontend-backend communication |
| PHP Sessions | Authentication and session management |

## 🗄️ Database Structure

The application uses MySQL to manage parent accounts, child profiles, daily challenges, and learning progress.

Main database tables:

- `parents` – Parent account information.
- `children` – Child profiles and screen-time information.
- `daily_challenges` – Available learning challenges.
- `challenge_progress` – Records completed challenges and earned stars.
- `stars` – Stores children's accumulated stars.

## 📁 Project Structure

```text
pre-edu-kids/
│
├── assets/
├── backend/
├── games/
│
├── index.html
├── db.php
│
├── login.php
├── register.php
├── check_session.php
│
├── child_dashboard.php
├── child_profile.php
├── save_child.php
│
├── daily_challenges.html
├── daily_challenges.php
├── challenge.js
├── log_challenge_completion.php
│
├── drawing.html
├── drawing.php
│
├── storytelling.html
├── storytelling.php
│
├── get_csrf_token.php
├── main.js
│
└── pre_edu_platform.sql
```

## ⚙️ Installation and Setup

### Requirements
- PHP 8.x
- MySQL or MariaDB
- Apache web server
- PHP MySQLi extension

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/pre-edu-kids.git
```

### 2. Configure the database

- Create a MySQL database.
- Import the sanitized `pre_edu_platform.sql` database schema.
- Configure the database connection in `db.php`.

### 3. Configure database credentials

Update the following settings according to your hosting environment:

```php
$host = "YOUR_DATABASE_HOST";
$username = "YOUR_DATABASE_USERNAME";
$password = "YOUR_DATABASE_PASSWORD";
$database = "YOUR_DATABASE_NAME";
```

### 4. Run the application

Place the project files inside your web server's document root and access the application through your local or hosted domain.

## 🔒 Security Considerations

- Password hashing using PHP's `password_hash()`.
- Password verification using `password_verify()`.
- CSRF token validation.
- Prepared SQL statements.
- Session-based authentication.
- Parent-child ownership validation.

**Note:** Never commit production database credentials, private user information, or real database records to a public repository.

## 🚀 Future Improvements

- Improved responsive design for mobile devices.
- More educational games and interactive activities.
- Enhanced parental monitoring dashboard.
- Learning analytics and progress reports.
- Improved accessibility for young learners.
- Stronger authentication and session security.
- Better challenge scheduling and progress tracking.

## 👨‍💻 Developer

**Md. Aminul Islam Rupak**

Computer Science & Engineering  
University of Liberal Arts Bangladesh (ULAB)

**Project:** Pre Edu Kids  
**Live Website:** https://preedukids.ct.ws/

---

*Built to make early learning more interactive, creative, and enjoyable.* 🌈
