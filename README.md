# SATS
DEMO

# TrackHire – Smart Applicant Tracking System

## Overview

TrackHire is a full-stack web application developed to streamline and simplify the recruitment process. It provides a centralized platform where recruiters can manage job vacancies and candidate applications, while candidates can explore job opportunities, submit applications, and track their application progress.

The system aims to reduce manual recruitment activities by organizing job postings, resume submissions, and application management through an integrated web-based solution.

## Key Features

### Authentication and User Management
- User registration and login.
- JWT-based authentication.
- Multiple user roles: Admin, Recruiter, Candidate, and Interviewer.
- User profile management through the backend API.

### Job Management
- Create and publish job vacancies.
- Manage job descriptions and requirements.
- Add company name, location, salary range, and application deadline.
- Maintain job statuses such as Open, Closed, and Draft.

### Candidate Features
- Browse available job opportunities.
- Search jobs by title and location.
- View job descriptions and requirements.
- Upload resumes and submit job applications.
- Track application status.

### Recruiter Features
- Access a recruitment dashboard.
- Create and manage job postings.
- View candidate applications.
- Review submitted resumes.
- Update application statuses.

### Additional Backend Modules
- Interview management models and REST API endpoints.
- Interview feedback models and REST API endpoints.
- Enquiry submission and management.

## Technology Stack

### Frontend
- React.js
- JavaScript
- Tailwind CSS
- Axios
- React Router
- Vite

### Backend
- Python
- Django
- Django REST Framework
- Simple JWT Authentication

### Database
- SQLite

## System Architecture

TrackHire follows a full-stack architecture consisting of three main layers:

1. **Frontend Layer:** React.js provides the user interface and handles user interactions.
2. **Backend Layer:** Django REST Framework processes requests, handles application logic, authentication, and API operations.
3. **Database Layer:** SQLite stores user information, job details, applications, interview records, feedback, and enquiries.

The frontend communicates with the backend through REST APIs using Axios. Data is exchanged in JSON format, while JWT tokens are used for authenticated requests.

## Application Workflow

1. Users register and log in to the application.
2. Users select their respective roles.
3. Recruiters create and publish job vacancies.
4. Candidates browse available job listings.
5. Candidates upload their resumes and submit applications.
6. Recruiters review applications and submitted resumes.
7. Recruiters update the application status.
8. Candidates can view their application progress.

## Backend Database Models

The backend contains the following models:

- **User:** Stores user details, contact information, and roles.
- **Job:** Stores job descriptions, requirements, location, salary, deadline, and status.
- **Application:** Stores candidate applications, uploaded resumes, cover letters, and application status.
- **Interview:** Stores interview schedules and related information.
- **Feedback:** Stores interviewer ratings and comments.
- **Enquiry:** Stores enquiries submitted by users.

## Project Structure

```text
TrackHire/
│
├── ats/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── recruitment/
│   ├── models.py
│   ├── views.py
│   ├── serializers.py
│   ├── permissions.py
│   └── urls.py
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── App.jsx
│       └── main.jsx
│
├── manage.py
└── db.sqlite3
```

## Future Enhancements

- AI-based resume screening.
- Intelligent candidate-job matching.
- Automated email notifications.
- Advanced recruitment analytics.
- Complete interview scheduling and feedback interface.
- Enhanced role-based access control.

## Project Objective

The objective of TrackHire is to develop an organized and user-friendly recruitment management platform that simplifies job posting, candidate applications, resume handling, and recruitment tracking.

## Project Category

Full-Stack Web Development | Recruitment Management System


