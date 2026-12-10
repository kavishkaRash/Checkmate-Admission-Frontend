
# Checkmate Admission — Frontend

A real-world full-stack web application designed and developed for Checkmate Admission, an international education consultancy specialising in university admissions and student visa services.

The platform provides a digital interface for prospective students while supporting internal administrative and student management operations.

**Live Website:** [checkmateadmission.com](https://checkmateadmission.com/)

---

## Project Overview

Checkmate Admission is a real client project independently designed and developed to address practical business requirements.

The application combines a public-facing website with an administrative management system, providing access to university information, academic programmes, appointment booking and student application management.

My responsibilities include frontend development, backend development, database integration, REST API design, deployment, maintenance and basic search engine optimisation (SEO).

---

## Key Features

### Public Website

- Modern and responsive user interface
- University exploration and detailed university profiles
- Academic programme and course information
- Tuition fees and admission requirements
- Student visa information
- Online appointment booking
- Automated appointment confirmation emails
- Desktop and mobile compatibility

### Administrative Dashboard

- Student information management
- Student registration and admission workflows
- University application management
- Visa application status management
- Client enquiry management
- Administrative data overview
- Responsive administrative interfaces

---

## Technology Stack

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)

The backend service is maintained in a separate repository and communicates with the frontend through REST APIs.

---

## System Architecture

```mermaid
flowchart TD
    A[Public Website Users] --> C[React Frontend]
    B[Administrative Users] --> C
    C -->|REST API Requests| D[Node.js and Express.js Backend]
    D --> E[(MongoDB Database)]
    D --> F[Email Service]
    F --> G[Appointment Acknowledgements]
```

---

## Deployment

- Deployed on a live custom domain
- Frontend and backend integration
- Responsive desktop and mobile interfaces
- Basic on-page SEO configuration
- Ongoing maintenance based on business requirements

**Production Website:** https://checkmateadmission.com/

---

## Planned Enhancements

The following features are planned for future development:

- Automated student payment reminders
- Automated generation of printable payment receipts
- AI-powered chatbot integration
- Further improvements to administrative workflows

These enhancements are not part of the currently implemented feature set.

---

## Project Status

![Status](https://img.shields.io/badge/Status-Live-2EA44F?style=for-the-badge)

The application is live, with ongoing maintenance and feature enhancements based on client requirements.

---

## Privacy and Confidentiality

This application was developed for a real business.

Production credentials, API keys, confidential business information and personal student records must not be included in public repository content or project demonstrations.

---

## Developer

**Kavishka Rashen**

Designed, developed and maintained as an independent full-stack development project.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kavishkaRash)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kavishka-rashen)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://kavishka-portfolio.netlify.app/)

---

*Designed and developed to address real-world business requirements through practical software solutions.*
