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

> **About this repository:** the source code of Rimal Tech is private. This repository is a showcase only: it explains what the project is, what it does, and the tools and technologies used to build it, with screenshots of the website.

---

## Overview

**Rimal Tech (رمال تك)** is the technology track of **Rimal X**, a business incubator and accelerator. Its goal is to turn tech ideas into real experiences, projects and initiatives, and to give people interested in technology a place to learn, experiment and build.

I designed and built the platform that runs it, end to end: a **public website** where visitors discover activities, register and receive their tickets, and a **team dashboard** where the Rimal Tech team manages activities, registrations and check-in on the day of the event.

The website is **Arabic first (right-to-left)**, with a full **English (left-to-right)** version.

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
| **Testing** | xUnit (unit and integration tests against a real SQL Server), Playwright (end-to-end), Node test runner |
| **Code Quality** | ESLint, typescript-eslint, GitHub Actions CI, Dependabot |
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
- Every endpoint is covered by an automated authorization test for every role
- Tests for capacity under simultaneous registrations, sign-in flows and failure cases
- Every push is built and tested automatically on GitHub Actions
- No secrets are ever stored in the repository

---

## Screenshots

### Home Page
<p align="center">
  <img src="screenshots/home.png" width="100%" alt="Rimal Tech home page" />
</p>

<p align="center"><em>More screenshots coming soon.</em></p>

---

## Contact

<p>
  <a href="https://www.linkedin.com/in/talal-altuwairiqi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/DEV_Talal"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://github.com/TalalAltuwairiqi"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>
