# 🏥 Hospital Management System (Backend Only)

A **Spring Boot REST API** project for managing hospital operations.  
This repository contains **only the backend** — no frontend UI is included.

---

## 🚀 Features
- 👨‍⚕️ **Doctor Management** – Add, update, and list doctors with specializations  
- 🧑‍🦱 **Patient Management** – Register patients, update details, view history  
- 📅 **Appointments** – Book, cancel, and track appointments  
- 📋 **Medical Records** – Store diagnoses, prescriptions, and reports  
- 💳 **Billing** – Generate invoices and track payments  

---

## ⚙️ Tech Stack
- **Spring Boot** – REST API framework  
- **Spring Data JPA + Hibernate** – ORM for database operations  
- **PostgreSQL/MySQL** – Database layer  
- **Spring Security** – Authentication & role-based access  
- **DTOs** – Clean, standardized API responses  

---

## 📂 Project Structure

---

## 🔑 Example API Endpoints
- `POST /patients` → Register patient  
- `GET /patients/{id}` → Get patient details  
- `POST /doctors` → Add doctor  
- `POST /appointments` → Book appointment  
- `PUT /appointments/{id}/cancel` → Cancel appointment  

---

## 🛠️ Setup Instructions
1. Clone the repo:  
   ```bash
   git clone https://github.com/your-username/hospital-management.git
   spring.datasource.url=jdbc:postgresql://localhost:5432/hospitaldb
   ```
2. Configure application.properties:
 ```
 spring.datasource.url=jdbc:postgresql://localhost:5432/hospitaldb
 spring.datasource.username=yourUser
 spring.datasource.password=yourPassword
 ```
3. Test APIs using Postman or cURL.
## 📌 Notes
- This repo is backend-only.
- Can be integrated with any frontend (React, Angular, Android Jetpack Compose).
- Designed for scalability and recruiter-friendly showcase.
