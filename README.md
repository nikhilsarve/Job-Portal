🧑‍💼 Online Job Portal System

A full-stack Online Job Portal web application designed to connect job seekers and recruiters on a single platform. The system enables recruiters to post jobs and manage applications, while job seekers can search, apply, and track job opportunities efficiently.

This project demonstrates strong fundamentals in Java backend development, database management, and role-based system design.

📌 Features
👤 Job Seeker Module

User registration and secure login

Create and update personal profile

Browse and search available job listings

Apply for jobs online

View application status

🏢 Recruiter / Employer Module

Recruiter registration and authentication

Post new job openings

View list of applicants for posted jobs

Manage job postings (update / delete)

⚙️ Admin / System Features

Role-based access control (Admin, Recruiter, Job Seeker)

Secure authentication and session handling

Data validation and error handling

Structured database design using MySQL

🛠️ Tech Stack
Layer	Technology
Backend	Java, Spring Boot
Frontend	HTML, CSS, Bootstrap
Database	MySQL
ORM	Hibernate / JPA
Tools	Git, GitHub
Server	Apache Tomcat
🗂️ Project Architecture

Controller Layer – Handles HTTP requests and responses

Service Layer – Business logic implementation

Repository Layer – Database interaction using JPA

Model Layer – Entity and data models

View Layer – UI components and pages

Follows MVC (Model–View–Controller) architecture for clean separation of concerns.

🧩 Database Design (High Level)

Users Table – Stores user credentials and roles

Job Table – Stores job posting details

Applications Table – Maps job seekers to applied jobs

Supports:

One-to-Many relationships

Foreign key constraints

Normalized schema design

🚀 How to Run the Project
Prerequisites

Java 8 or above

MySQL Server

Maven

IDE (IntelliJ / Eclipse)

Steps

Clone the repository

git clone https://github.com/nikhilsarve/Job-Portal.git


Open project in IDE

Configure MySQL database in application.properties

Run the Spring Boot application

Access the application via browser

📈 Learning Outcomes

Hands-on experience with Java Spring Boot

Understanding of RESTful architecture

Practical exposure to SQL queries and database design

Implementation of authentication & authorization

Real-world experience with CRUD operations

Git & GitHub version control workflow

🔮 Future Enhancements

Resume upload and download feature

Email notifications for job applications

Advanced job filtering and recommendations

Admin dashboard with analytics

REST API documentation using Swagger

👨‍💻 Author

Nikhil Sarve
📍 Pune, Maharashtra
🔗 LinkedIn

💻 GitHub

📜 License

This project is developed for academic and learning purposes.
Feel free to fork and enhance.
