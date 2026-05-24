# Sevent – VNU-HCM Student Event Aggregation Website

A specialized event aggregation platform designed for VNU-HCM students to discover, save, and manage university events more conveniently.

---

## 📌 Overview

VNU-HCM students often struggle to keep track of campus events because information is scattered across university websites, social media pages, student clubs, and word-of-mouth channels.  
Sevent was built to solve this problem by providing a centralized platform exclusively for VNU-HCM events.

### ✨ Features
- 🔍 Browse and discover campus events
- ❤️ Save favorite events
- ⏰ Set custom email reminders
- 📂 Organize saved events into folders
- 📅 View detailed event information
- 📍 Quick access to event time and location
- 🔄 Real-time interaction updates

---

# 🛠 Tech Stack

## Frontend
- React
- JavaScript
- HTML/CSS

## Backend
- Node.js
- Express.js

## Database
- MongoDB Atlas

## Additional Services
- Cloudinary
- Brevo API
- cron-job.org

---

### Architecture Flow

```text
Frontend (React)
       ↓
RESTful APIs
       ↓
Backend (Node.js + Express)
       ↓
MongoDB Atlas
```

Additional services:
- Brevo API for sending reminder emails
- cron-job.org for scheduled reminder execution
- Cloudinary for image hosting

---

# ⏰ Reminder System

Users can:
- Create reminders for events
- Choose custom reminder times
- Receive automated email notifications

### Reminder Workflow

```text
User → Frontend → API Request
      ↓
Backend Validation
      ↓
Store Reminder in MongoDB
      ↓
Cron Scheduler Checks Pending Reminders
      ↓
Brevo API Sends Email
      ↓
Reminder Marked as Sent
```

# 🔗 Resources

## Frontend Repository
[FE_Sevent Repository](https://github.com/anhdangtr/FE_Sevent)

## Backend Repository
[BE_Sevent Repository](https://github.com/anhdangtr/BE_Sevent)

## Live Website
[Sevent Website](https://seventwebsite.vercel.app)

## API Documentation
[Swagger API Docs](https://seventwebsite.onrender.com/api-docs/)

## SLide presentattion
[SLide] (https://drive.google.com/file/d/1P6yJkv2Z1HEWrGsjfCjYrGsJ-sicZ-mP/view?usp=drive_link)

---

# 👨‍💻 Authors

- Dang Thi Tram Anh – 23520038
- Do Thi Nhu Y – 23521842

---

# 📖 Course Information

- University of Information Technology – VNU-HCM
- Faculty of Information Systems
- Web Development Course – MSIS207.Q13.CTTT
- Lecturer: Dr. Nguyen Thanh Binh
