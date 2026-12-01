<h1 align="center">Rimal Tech Activity Management Platform</h1>

<h3 align="center">رمال تك | Website, Ticketing &amp; Team Dashboard for the Tech Track of Rimal X</h3>

<p align="center">
  <img src="screenshots/home.png" width="100%" alt="Rimal Tech website home page" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="ASP.NET Core" />
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure" />
</p>

<p align="center">
  <a href="https://rimaltech-x.com"><img src="https://img.shields.io/badge/Visit%20the%20Website-rimaltech--x.com-F97316?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit the website: rimaltech-x.com" /></a>
</p>

> **About this repository:** the source code of Rimal Tech is private. This repository is a showcase only: it explains what the project is, what it does, and the tools and technologies used to build it, with screenshots of the website.

---

## Overview

**Rimal Tech (رمال تك)** is the technology track of **Rimal X**, a business incubator and accelerator. Its goal is to turn tech ideas into real experiences, projects and initiatives, and to give people interested in technology a place to learn, experiment and build.

I designed and built the platform that runs it, end to end: a **public website** where visitors discover activities, register and receive their tickets, and a **team dashboard** where the Rimal Tech team manages activities, registrations and check-in on the day of the event.

The website is **Arabic first (right-to-left)**, with a full **English (left-to-right)** version.

**Live website:** [rimaltech-x.com](https://rimaltech-x.com)

---

## Key Features

### Public Website
- Browse activities: events, training camps and **Rimal Inspires** (أمسيات رمال) gatherings
- Activity pages with details, dates, capacity and images
- Registration for free and paid activities, with online payment while registering
- **QR code tickets** sent by email, with a private link to view each ticket
- **Sign in with Google** for visitors, and a "My Tickets" page
- About, organization structure and contact pages
- Arabic and English with one click

### Team Dashboard
- **Overview** with key numbers about activities and registrations
- **Activities:** create, edit, publish and cancel activities, with image uploads
- **Registrations:** search, filter, view details and export to CSV
- **QR scanner** for check-in at the door, using the phone or laptop camera
- **Team management** with roles (Administrator, Organizer, Scanner) and email invitations
- **Audit log** of important actions, and site settings

### Platform
- Seat capacity and duplicate registrations protected, even when many people register at the same time
- Reliable email delivery for tickets and notifications
- Uploaded images are checked, resized and converted to WebP
- Clear, consistent error messages in both languages

---

## Tools &amp; Technologies

| Area | Tools |
|---|---|
| **Backend** | C#, ASP.NET Core Web API (.NET 10), Minimal APIs, FluentValidation |
| **Database** | SQL Server, Entity Framework Core, migrations |
| **Authentication** | ASP.NET Core Identity, Google sign-in, two-factor authentication for administrators |
| **Frontend** | HTML, CSS, TypeScript (strict), native ES modules, Vite, no framework |
| **Email &amp; Tickets** | MailKit (SMTP), QRCoder for QR code tickets |
| **Images** | SkiaSharp (WebP), Azure Blob Storage |
| **Hosting** | Microsoft Azure App Service |
| **API Documentation** | OpenAPI, Scalar |
| **Code Quality** | ESLint, typescript-eslint, GitHub Actions, Dependabot |
| **Tools** | Visual Studio, VS Code, Git, GitHub |

---

## How It Is Built

- **Feature-based backend:** each feature (activities, registrations, tickets, check-in, payments, team, and more) lives in its own area, so the system stays easy to maintain and extend.
- **One deployment:** the API also serves the website on the same domain, so the whole platform runs as one app.
- **Contract first:** the website and the API agree on a documented API contract, which made it possible to build both sides in parallel.
- **Documented decisions:** more than 20 architecture decision records explain *why* each important choice was made.

---

## Security &amp; Quality

- Secure cookie-based sessions and protection against cross-site request forgery
- Separate sign-in for visitors and staff, with role-based permissions checked by the API on every request
- Two-factor authentication for administrators
- Rate limiting, security headers and a strict Content Security Policy
- No secrets are ever stored in the repository

---

## Screenshots

A short tour of the live website at [rimaltech-x.com](https://rimaltech-x.com).

### 1. Home Page: Who We Are
The first page a visitor sees. It introduces Rimal Tech and its message, *"We activate ideas and create impact"*, explains the journey **from idea to impact** (ideas, initiatives, impact), what the team focuses on, and its vision, mission and values. The side menu leads to every part of the site, with Google sign-in and the language switch always one click away.

<p align="center">
  <img src="screenshots/home-full.png" width="100%" alt="Rimal Tech home page, full view" />
</p>

### 2. Full English Version
Every page is available in English. One click switches the whole site, and the layout flips from right-to-left to left-to-right, so it feels natural in both languages.

<p align="center">
  <img src="screenshots/home-english.png" width="100%" alt="Rimal Tech home page in English" />
</p>

### 3. Rimal Evenings (أمسيات رمال)
Each kind of activity has its own page: events, training camps and Rimal Evenings, where the community meets people with experience in technology and entrepreneurship. Upcoming activities appear at the top, and past ones are kept in an archive so visitors can see what the community has done.

<p align="center">
  <img src="screenshots/evenings.png" width="100%" alt="Rimal Evenings page with the archive of past evenings" />
</p>

### 4. Activity Details
Every activity has its own page with a cover image, a description, the speaker, and a summary card with the price, date, time, place and type of attendance (in person or online). From here a visitor registers in a few steps and can copy the link to share it. Paid activities are paid online while registering.

<p align="center">
  <img src="screenshots/activity-details.png" width="100%" alt="Activity details page" />
</p>

### 5. My Tickets
After registering, the visitor receives a **QR code ticket** by email. Signed-in visitors see all their tickets in one place on any device. Anyone else can find their tickets with their email address, and the links are sent to that address, so tickets stay private. At the door, the team scans the QR code from the dashboard to check the visitor in.

<p align="center">
  <img src="screenshots/tickets.png" width="100%" alt="My Tickets page" />
</p>

### 6. Contact Us
A simple form for general questions, partnership requests and technical support. Messages go straight to the Rimal Tech team.

<p align="center">
  <img src="screenshots/contact.png" width="100%" alt="Contact Us page" />
</p>

### 7. On the Phone
The whole website is designed for phones too, with a compact top bar and menu, so visitors can browse, register and show their tickets right from their phone.

<p align="center">
  <img src="screenshots/mobile.png" width="320" alt="Rimal Tech website on a phone" />
</p>

---

## Contact

<p>
  <a href="https://www.linkedin.com/in/talal-altuwairiqi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/DEV_Talal"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://github.com/TalalAltuwairiqi"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>
