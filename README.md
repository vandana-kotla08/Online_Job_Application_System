# Online Job Portal

A simple and lightweight Online Job Portal application developed using Java 8 and Spring Boot. This application connects job seekers and employers on a single platform, allowing candidates to search and apply for jobs while employers can post and manage job listings.

---

## Overview

The Online Job Portal streamlines the recruitment process by connecting employers and job seekers. Employers can create job postings with detailed descriptions, while candidates can explore opportunities based on their skills and preferences. The system also supports application management and status tracking.

---

## Technologies Used

- Java 8
- Spring Boot
- Spring Security with JWT Authentication
- PostgreSQL
- Hibernate (JPA)
- Maven
- Swagger (API Documentation)
- Postman (API Testing)

---

## Software Used

- IntelliJ IDEA – Backend Development
- PostgreSQL – Database Management
- Postman – API Testing

---

## Features

### Administrator Module
- Login to the system
- Register new administrators
- Manage job categories
- View all jobs and applicants
- Manage employers and employees

### Employer Module
- Register and login
- Post job listings
- View applicants for posted jobs
- Update application status

### Employee Module
- Register and login
- Search and view available jobs
- Apply for jobs
- Update profile details
- Track applied jobs and application status
- Cancel job applications

---

## Project Structure

```text
src/
 └── main/
     ├── java/
     └── resources/
pom.xml
```

---

## API Endpoints

### Authentication APIs

- `POST /api/auth/login` – Login and generate JWT token
- `POST /api/auth/signin` – Register a new user

### Employer APIs

- `POST /api/employers` – Create employer
- `POST /api/employers/{id}/jobs` – Create a job posting
- `GET /api/employers` – Get all employers
- `GET /api/employers/{id}/jobs` – Get employer jobs
- `DELETE /api/employers/{id}/jobs/{jobId}` – Delete a job

### Employee APIs

- `POST /api/employees` – Create employee
- `GET /api/employees` – Get all employees
- `GET /api/employees/{id}` – Get employee by ID
- `POST /api/employees/{id}/jobs/{jobId}/apply` – Apply for a job

### Job APIs

- `GET /api/jobs` – Get all jobs
- `GET /api/jobs/{id}` – Get job by ID
- `GET /api/jobs/search` – Search for jobs

---

## Database Schema

The application uses PostgreSQL as its relational database and Hibernate/JPA for database operations.

_Add your database schema or ER diagram image here._

---

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/vanitha00/Online_Job_Application_System.git
```

### 2. Open the Project

Open the cloned project in IntelliJ IDEA or any Java IDE and import it as a Maven project.

### 3. Configure the Database

- Navigate to `src/main/resources/application.properties`.
- Update the following database configurations:
  - Database URL
  - Username
  - Password

### 4. Run the Application

- Make sure PostgreSQL is running.
- Start the Spring Boot application.
- The application will run at:

```text
http://localhost:8080
```

### 5. Test the APIs

Use Postman to test the REST API endpoints and Swagger to explore the API documentation.

---

## Author

**Kotla Vandana**

---
