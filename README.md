# 🏋️ Gym Management System – Entity Relationship Model

## 📘 Introduction
This project presents an **Entity–Relationship (ER) model** for a gym management system.  
It is designed to replace a manual card-based registration system with a structured database solution.

The model ensures:
- Accurate member registration
- Proper session allocation
- Controlled coaching assignments
- Reduced human error in gym operations

---

## 🧩 Problem Context
A gym chain currently manages members and sessions manually, leading to:
- Members attending unregistered sessions
- Errors in session allocation
- Difficulty tracking gym operations across multiple branches

This ER model provides a **structured database solution** to solve these issues.

---

## 🏢 Entities and Descriptions

### 1. Gymnasium
Represents each gym branch in the system.

**Attributes:**
- gym_id (Primary Key)
- name
- address
- phone number

**Description:**
Each gym has multiple members and multiple training sessions.

---

### 2. Member
Represents individuals registered in the gym.

**Attributes:**
- member_id (Primary Key)
- first_name
- last_name
- address
- date_of_birth
- gender
- gym_id (Foreign Key)

**Description:**
Each member belongs to one gymnasium and can register for multiple sessions.

---

### 3. Session
Represents training classes offered by the gym.

**Attributes:**
- session_id (Primary Key)
- sport_type
- schedule
- max_capacity (≤ 20)
- gym_id (Foreign Key)

**Description:**
Each session belongs to one gym and can host multiple members.

---

### 4. Coach
Represents trainers responsible for conducting sessions.

**Attributes:**
- coach_id (Primary Key)
- first_name
- last_name
- age
- specialty

**Description:**
Coaches can lead multiple sessions, but each session is limited to a maximum of 2 coaches.

---

## 🔗 Relationships

### 1. Gymnasium ↔ Member (1 : N)
- One gym has many members
- Each member belongs to one gym

---

### 2. Gymnasium ↔ Session (1 : N)
- One gym offers many sessions
- Each session belongs to one gym

---

### 3. Member ↔ Session (M : N)
- A member can register for multiple sessions
- A session can have multiple members
- Maximum capacity: **20 members per session**

### 🔧 Associative Entity: Registration
- registration_id (Primary Key)
- member_id (Foreign Key)
- session_id (Foreign Key)

---

### 4. Session ↔ Coach (M : N)
- A session can have up to **2 coaches**
- A coach can lead multiple sessions

### 🔧 Associative Entity: Session_Coach
- id (Primary Key)
- session_id (Foreign Key)
- coach_id (Foreign Key)

---

## 📌 Business Rules / Constraints
- Each session has a maximum capacity of **20 members**
- Each session is led by **maximum 2 coaches**
- Each member belongs to only **one gym**
- Each session belongs to only **one gym**
- Registration is required before attending a session

---

## 🖼️ ER Diagram
The ER diagram visually represents:
- Entities (Gymnasium, Member, Session, Coach)
- Relationships (1:N and M:N)
- Associative entities (Registration, Session_Coach)
- Constraints and cardinalities

> *(Attach the generated ER diagram image here in your submission)*

---

## 🎯 Benefits of the System
- Eliminates manual registration errors
- Ensures controlled session attendance
- Improves scalability for multiple gym branches
- Provides structured data for reporting and analytics
- Enhances operational efficiency

---

## 🚀 Conclusion
This ER model provides a solid foundation for implementing a **relational database system** for a gym management platform. It ensures data consistency, reduces operational errors, and supports future system scalability.

---
