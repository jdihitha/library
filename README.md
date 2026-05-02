🎓 Student Management System

A simple and robust Student Course Management System built using Spring Boot, Spring Data JPA, JSP, and MySQL.
This application helps manage students and their course assignments using relational database mapping.

✨ Features
📋 View Students – Display all students with their assigned course details
➕ Add Student – Register new students and assign courses
✏️ Edit Student – Update student details and modify course mapping
🔗 Relational Mapping – Student–Course relationship using JPA (inner join)
💾 Database Integration – Persistent storage using MySQL + Hibernate
🛠️ Tech Stack
Java 17
Spring Boot 3.2.0
Spring Data JPA
Spring MVC
JSP + JSTL
MySQL
Maven
🗄️ Database Setup
Start MySQL server on localhost:3306
Create database:
CREATE DATABASE student;
Tables will be auto-generated using:
spring.jpa.hibernate.ddl-auto=update
🚀 How to Run
Clone the repository
Open terminal in project folder
Run:
mvn spring-boot:run

or

./mvnw spring-boot:run
Open browser:
http://localhost:8080
📁 Project Structure
controller – Handles web requests and routing
service – Business logic layer
repository – Database operations (Spring Data JPA)
entity – JPA models (Student, Course)
webapp/WEB-INF/jsp – JSP frontend pages
