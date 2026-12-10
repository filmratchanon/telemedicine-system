
# Telemedicine Registration System

A web-based registration system for Telemedicine services at Kamphaeng Phet Hospital, developed based on the requirements of a [Senior Professional Nurse](https://www.kppmu.go.th/personnel?dpm=7&page=2) and [adopted for actual use by the Mayor of Kamphaeng Phet Municipality](https://www.kppmu.go.th/news-detail?hd=1&id=124000).

## Project Overview

This project was developed to improve and streamline the registration process for Telemedicine services at Kamphaeng Phet Hospital.

The project was based on a workflow provided by a Senior Professional Nurse. My responsibility was to understand the existing process, reverse-engineer the legacy Google Apps Script developed by another developer without documentation, and modernize the system.

The updated system maintains the familiar workflow for both nurses and patients, allowing them to continue using existing processes without having to learn a completely new system.

The entire project was developed using **free services with a total budget of 0 THB**.

## Key Features

- **24/7 Patient Registration:** Patients can register for Telemedicine services anytime.
- **24/7 LINE Notifications:** Automated registration notifications are delivered to nursing staff through LINE.
- **Familiar Workflow:** Maintains the existing workflow for nurses and patients, requiring no additional learning.
- **Zero-Cost Development:** Developed entirely using free services.

## Screenshots

<p align="left">
  <img src="https://res.cloudinary.com/dpa96jvla/image/upload/v1789533029/1747791924700_124000_g4_vc7jbg.jpg" width="32%" alt="Registration Page" />
  <img src="https://res.cloudinary.com/dpa96jvla/image/upload/v1796868564/1747791923805_124000_g2_utfiq5.jpg" width="32%" alt="Registration Form" />
  <img src="https://res.cloudinary.com/dpa96jvla/image/upload/v1796868599/1747791923014_124000_g0_kabidp.jpg" width="32%" alt="Registration Management" />
</p>

## System Architecture

```mermaid
flowchart TD
    A[Patient] --> B[Next.js Web Application]
    B -->|API Request| C[Google Apps Script]
    C -->|Store Registration Data| D[(Google Sheets)]
    C -->|Push Notification| E[LINE Messaging API]
    E --> F[Nursing Staff]
```

## Tech Stack

- **Frontend:** Next.js, Tailwind CSS
- **Backend:** Google Apps Script
- **Data Storage:** Google Sheets
- **Messaging:** LINE Messaging API

## Performance

- **Google PageSpeed Insights:** 100 Performance Score.
- **Google Search:** Ranked #1.
