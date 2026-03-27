# 📚 Airtable Tutoring Management System
### Built with Airtable · Interface Designer · Airtable Automations · Slack · Gmail

![Status](https://img.shields.io/badge/Status-Live%20%E2%9C%85-brightgreen?style=for-the-badge)
![Airtable](https://img.shields.io/badge/Airtable-18BFFF?style=for-the-badge&logo=airtable&logoColor=white)
![Automations](https://img.shields.io/badge/Automations-4-5C6BC0?style=for-the-badge)
![Students](https://img.shields.io/badge/Students-100+-orange?style=for-the-badge)
![Tutors](https://img.shields.io/badge/Tutors-20+-blue?style=for-the-badge)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white)

---

## 📌 Project Overview

A fully centralised **Tutoring Management System** built in **Airtable** for a fast-growing tutoring company with **100+ students** and **20+ tutors**. The system replaces scattered Google Workspace processes with a single, structured hub — giving admins full visibility and tutors filtered access to only their assigned students.

The system includes:
- ✅ **5 interconnected tables** covering students, tutors, sessions, classes and notifications
- ✅ **20 filtered tutor views** — each tutor sees only their own students
- ✅ **Interface Designer dashboards** — clean, custom UI per tutor
- ✅ **4 automated workflows** — real-time alerts via email and Slack
- ✅ **Complete notification audit trail** via the Notification Log Tracker
- ✅ **Full SOP documentation** — version-controlled, 13-page guide

> *"From scattered Google Sheets to a centralised, automated management system — 100+ students, 20+ tutors, zero manual notifications."*

---

## 🎬 Loom Walkthrough

[![▶ Watch Full System Walkthrough](https://img.shields.io/badge/▶%20Watch-Full%20System%20Walkthrough-18BFFF?style=for-the-badge)](https://drive.google.com/file/d/1y0AOMZ6oNDG5f49CqG86LZxtbYGB3Oeh/view?usp=sharing)

---

## 🏗️ System Architecture

The five tables are interconnected through Airtable's linked record and lookup field system:

```
STUDENTS (Master Table)
       |              |
       |              |
    TUTORS         CLASSES/SESSIONS
       |              |
       +------+-------+
              |
    SESSION TRACKING
    (Homework & Attendance)
              |
    NOTIFICATION LOG TRACKER
    (Audit trail of all alerts)
```

---

## 🗄️ Five Core Tables

### 1. 👨‍🎓 Students (Master Table)
The central hub — all student and parent information lives here.

| Field | Type | Purpose |
|---|---|---|
| Student Name | Single line text | Primary identifier |
| Email / Phone | Email / Phone | Direct student contact |
| Parent Name / Email / Phone | Text / Email / Phone | Parent/guardian contact |
| Assigned Tutor | Link to Tutors | Links to one or more tutors |
| Group Classes | Link to Classes | Enrolled group sessions |
| Tutor Email | Lookup | Pulled from Tutors table for automations |
| Active Status | Single select | Active / Inactive / On Hold |

---

### 2. 👩‍🏫 Tutors Table
Stores all tutor records. The `Assigned Students` field is auto-populated via reverse link from the Students table.

| Field | Type | Purpose |
|---|---|---|
| Tutor Name | Single line text | Primary identifier |
| Email | Email | Used for automated notifications |
| Phone | Phone | Contact number |
| Assigned Students | Link to Students | Auto-populated — do not edit manually |
| Total Students | Count | Auto-counts linked students |
| Slack Username | Single line text | For Slack notifications (e.g. sarah.janet) |

---

### 3. 📋 Session Tracking (Homework & Attendance)
Tracks individual tutoring sessions — attendance, homework and test dates.

| Field | Type | Purpose |
|---|---|---|
| Session Date | Date | When the session occurred |
| Session Type | Single select | 1:1 / Group Class / Makeup Session |
| Attendance Status | Single select | Present / Absent / Late / Cancelled |
| Homework Assigned | Checkbox | Whether homework was set this session |
| Homework Status | Single select | Not Assigned / Pending / Complete / Incomplete / Overdue |
| Homework Due Date | Date | Submission deadline |
| Test Date | Date | Upcoming test — triggers reminder automation |
| Homework Alert Sent | Checkbox | Updated by automation — prevents duplicate alerts |

---

### 4. 🗓️ Classes/Sessions Table
Group class schedules and information, linked to enrolled students and assigned tutors.

---

### 5. 📊 Notification Log Tracker
Complete audit trail of every automated notification sent — trigger type, recipient, timestamp and status.

---

## 🔐 Roles & Permissions

| Role | Access Level | Permissions |
|---|---|---|
| **Administrator** | Creator / Owner | Full edit access to all tables, views and automations |
| **Tutor** | Editor / Commenter | Filtered view — own assigned students only |
| **System Admin** | Owner | Configure automations, manage permissions, audit logs |

### Setting Up a Tutor View (20 views built)
1. Navigate to Students (Master Table)
2. Click `+` to create a new Grid view
3. Name it `[Tutor Name]'s Students`
4. Add filter: `Assigned Tutor` contains `[Tutor Name]`
5. Hide sensitive admin-only fields
6. Share base with tutor → set permission: Editor or Commenter
7. **Best practice:** Use Interface Designer for a cleaner tutor dashboard

---

## ⚡ 4 Automated Workflows

### Automation 1 — 🎓 New Student Onboarding
**Trigger:** Record created in Students (Master Table)

**Actions:**
- Sends email to assigned tutor with full student details
- Optional welcome email to parent/guardian
- Creates record in Notification Log Tracker

**Result:** Tutor notified within 1–2 minutes of student assignment

---

### Automation 2 — 📝 Homework Incomplete Alert
**Trigger:** Homework Status = `Incomplete` or `Overdue` AND modified in last 1 hour

**Actions:**
- Sends Slack message to assigned tutor
- Optional Slack/email notification to parent
- Updates `Homework Alert Sent` checkbox (prevents duplicates)
- Creates record in Notification Log Tracker

**Result:** Tutor alerted immediately; parent optionally notified

---

### Automation 3 — 🚨 Absence Alert
**Trigger:** Attendance Status = `Absent` in Session Tracking

**Actions:**
- Email/Slack to tutor and parent with session date and student details
- Creates record in Notification Log Tracker

**Result:** Instant notification; absence logged for admin review

---

### Automation 4 — 📅 Test Reminder
**Trigger:** Test Date field is within X days of today

**Actions:**
- Email reminder to student and parent
- Slack notification to assigned tutor

**Result:** Proactive reminder — no manual tracking needed

---

## 📈 Business Impact

| Area | Before | After |
|---|---|---|
| Student records | Scattered across Google Sheets | Centralised in Airtable |
| Tutor access | Full spreadsheet visibility | Filtered — own students only |
| Homework tracking | Manual checks required | Automated Slack/email alerts |
| Absence notifications | Admin manually contacts parents | Instant automated alerts |
| Test reminders | No system — reminders missed | Auto-triggered X days before |
| Audit trail | No record of notifications | Complete log in Notification table |
| Scalability | Difficult at 100+ students | Scales to any volume effortlessly |

---

## 📁 Repository Contents

```
airtable-tutoring-management-system/
│
├── docs/
│   ├── Gloria_s_Tutoring_Company_SOP.pdf     # Full 13-page SOP
│   └── Airtable_Tutoring_Report.pdf           # Project delivery report
│
├── screenshots/
│   ├── students_master_table.png
│   ├── session_tracking_table.png
│   ├── tutor_filtered_view.png
│   ├── interface_designer_dashboard.png
│   ├── automation_new_student.png
│   ├── automation_homework_alert.png
│   └── notification_log_tracker.png
│
└── README.md
```

---

## 🚀 How to Replicate This System

### Prerequisites
- Airtable account (Free or Pro — Pro required for automations)
- Slack workspace (for Slack notifications)
- Gmail account connected to Airtable automations

### Setup Steps
1. **Create the Airtable base** — name it `Tutoring Management System`
2. **Build 5 tables** — Students, Tutors, Session Tracking, Classes, Notification Log
3. **Set up linked record fields** — connect Students ↔ Tutors ↔ Session Tracking
4. **Add lookup fields** — pull Tutor Email, Parent Email into Session Tracking for automations
5. **Create 20 filtered views** — one per tutor using the setup process above
6. **Build Interface Designer dashboards** — one per tutor for clean UX
7. **Configure 4 automations** — connect email and Slack credentials
8. **Test each automation** — verify triggers fire and notifications land correctly
9. **Document and share** — share filtered views with tutors; full access to admins

---

## 🔮 Future Improvements

| Feature | Description |
|---|---|
| 👪 Parent Portal | Interface Designer dashboard for parents to view homework and sessions |
| 💳 Payment Tracking | Invoicing table linked to students for fee management |
| 📊 Progress Reports | Auto-generate monthly PDF progress reports per student |
| 📱 WhatsApp Alerts | Extend notifications to WhatsApp via Twilio or n8n |
| 📝 Student Self-Registration | Airtable intake form that auto-populates the base |
| 🤖 AI Tutor Matching | Use subject and schedule data to auto-suggest best tutor matches |

---

## 📄 Documentation

This project is fully documented with a **13-page Standard Operating Procedure (SOP)** covering:
- System architecture and table relationships
- All field definitions and field types
- Role-based permissions setup
- Step-by-step guides for admins and tutors
- Automation configuration details
- Troubleshooting and FAQs
- Glossary of Airtable terms

The SOP is included in the `/docs` folder of this repository.

---

## 👩🏾‍💻 About the Builder

**Gloria Njorteah** — Strategic Business Analyst & AI Automation Specialist

Built as part of an AI automation portfolio — demonstrating advanced Airtable architecture, role-based access control, Interface Designer and multi-channel automated notification systems for a real business use case.

- 🌍 [LinkedIn](https://www.linkedin.com/in/gloria-njorteah)
- 💼 [Upwork](https://www.upwork.com/freelancers/gloinnovate)
- 🐙 [GitHub](https://github.com/Glorious75)

> *Available to build Airtable systems, CRM databases and automation workflows for your business. Let's talk.*

---

*Built with 📊 using Airtable | Tutoring Management System · February 2026*
