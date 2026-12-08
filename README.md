# Skill Bridge Lanka

A full-stack career-development platform that helps Sri Lankan IT students assess skills, find learning resources, receive counselling, track progress, and apply for suitable jobs.

## Features

- Student and counselor registration and login
- JWT authentication and role-based access
- Skill assessments and gap analysis
- IT learning resources, courses, notes, reviews, and enrollments
- Counselling bookings and session management
- Job listings and application tracking
- Career readiness dashboard and job recommendations
- Administrator management for users, jobs, courses, and questions

## Technologies

- **Frontend:** React 19, Vite, React Router, Chart.js
- **Backend:** Java 17, Spring Boot, Spring Security, Spring Data JPA
- **Database:** MySQL
- **Authentication:** JWT and BCrypt
- **Build Tools:** Maven and npm

## Screenshots

| Home | Skill Level |
|------|-------------|
| <img src="screenshots/Home.jpeg" width="400"> | <img src="screenshots/skill%20level.jpeg" width="400"> |

| Quiz | Skill Gap |
|------|-----------|
| <img src="screenshots/quiz.jpeg" width="400"> | <img src="screenshots/skill%20gap.jpeg" width="400"> |

| Improve Skills | Courses |
|----------------|---------|
| <img src="screenshots/improve%20skills.jpeg" width="400"> | <img src="screenshots/courses.jpeg" width="400"> |

| Job Analysis | Progression |
|--------------|-------------|
| <img src="screenshots/job%20analysis.jpeg" width="400"> | <img src="screenshots/progression.jpeg" width="400"> |

| Counselling | Book Counselling |
|-------------|------------------|
| <img src="screenshots/counselling.jpeg" width="400"> | <img src="screenshots/Book%20counselling.jpeg" width="400"> |

## Project Structure

```text
Backend/
├── User_Managment/
├── Skill_Managemnt/
├── Counselling_Management/
├── IT_Learning_Management/
└── progress-tracking-management/

Frontend/
└── my-react-app/
```

## Backend Services

| Service | Port |
|---|---:|
| User Management | 8081 |
| Skill Management | 8082 |
| Counselling Management | 8083 |
| IT Learning Management | 8084 |
| Progress Tracking | 8085 |

## Requirements

- Java JDK 17+
- Node.js 20+
- npm
- Maven
- MySQL 8+

## Setup

### 1. Configure MySQL

Start MySQL and update each backend service's `application.properties` file with your database username and password.

### 2. Run the Backend Services

Open a separate terminal for each service:

```bash
cd Prototype_Skill_Bridge_Lanka-main/Backend/User_Managment
./mvnw spring-boot:run

cd Prototype_Skill_Bridge_Lanka-main/Backend/Skill_Managemnt
./mvnw spring-boot:run

cd Prototype_Skill_Bridge_Lanka-main/Backend/Counselling_Management
./mvnw spring-boot:run

cd Prototype_Skill_Bridge_Lanka-main/Backend/IT_Learning_Management
./mvnw spring-boot:run

cd Prototype_Skill_Bridge_Lanka-main/Backend/progress-tracking-management
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd` instead of `./mvnw`.

### 3. Run the Frontend

```bash
cd Prototype_Skill_Bridge_Lanka-main/Frontend/my-react-app
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## Security

- JWT-based authentication
- BCrypt password hashing
- Role-based authorization
- Spring Security
- Protected administration and profile endpoints

## Testing

```bash
# Frontend
cd Prototype_Skill_Bridge_Lanka-main/Frontend/my-react-app
npm run lint
npm run build

# Backend
./mvnw test

