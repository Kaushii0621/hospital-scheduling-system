# 🇱🇰 Centralized Hospital Test Scheduling & Triage System

An automated triage and digital scheduling engine designed specifically for Sri Lankan government hospitals to eliminate long queues and physical waiting times for medical tests (Blood Tests, ECG, Echo).

---

## 🎯 Problem Statement
In many public hospitals in Sri Lanka, patients spend hours in line just to get an appointment date for diagnostic tests. This leads to corridor congestion, delayed medical treatments, and ineffective queue management.

---

## 💡 Solution Overview
This system introduces an **e-Triage & SMS-First** model:
1. **Doctor Desk:** Doctors enter test requests and set a clinical urgency flag (Urgent, Priority, Routine).
2. **Scheduling Logic:** The system automatically calculates and locks the next available slot based on urgency.
3. **SMS Gateway:** Patients receive an automated SMS with their exact date, time slot, and preparation instructions, eliminating the need to wait in line for a physical appointment ticket.
4. **Lab Dashboard:** Laboratory and Echo technicians receive a real-time digital roster of incoming daily patients.

---

## 🛠️ Tech Stack & Tools
* **Frontend:** HTML5, CSS3, JavaScript (ES6)
* **UI Framework:** Bootstrap 5
* **Data Persistence:** LocalStorage API
* **Version Control:** Git & GitHub Desktop

---

## 🚀 How to Run the Project
1. Clone or download this repository to your local machine.
2. Open `index.html` in any modern web browser (Google Chrome, Microsoft Edge, Firefox).
3. Use the **Doctor's Portal** to submit a test request and generate an automated date + SMS notification.
4. Open the **Lab Dashboard** to view the updated daily roster.

---

## 📌 Main Modules
* `index.html` - System navigation hub
* `doctor-request.html` - Triage input & automated scheduling engine
* `lab-dashboard.html` - Daily lab manifest & patient tracking