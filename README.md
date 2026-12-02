# Bleed OS – Smart Subscription Bleed Tracker

> **Take control of your recurring expenses.**

Bleed OS is a smart subscription management platform designed to help users track recurring expenses, manage subscriptions, monitor upcoming renewals, and identify potential savings opportunities.

The platform provides a centralized dashboard where users can understand their subscription spending, organize recurring payments, and make better financial decisions.

---

## Project Overview

In today's digital world, people subscribe to multiple services such as Netflix, Spotify, YouTube Premium, ChatGPT Plus, Adobe Creative Cloud, and other digital platforms.

Managing all these subscriptions can become difficult. Users may forget renewal dates, overlook unused subscriptions, or underestimate their total recurring expenses.

Bleed OS aims to solve this problem by bringing all subscriptions together in one organized platform.

## Key Features

### 1. Personal Dashboard
- View total monthly recurring expenses.
- View estimated annual subscription expenses.
- Track the number of active subscriptions.
- Monitor upcoming renewals.
- View potential savings opportunities.

### 2. Subscription Management
- Add new subscriptions.
- View all subscriptions in one place.
- Edit subscription details.
- Delete subscriptions.
- Search and filter subscriptions.
- Manage active, paused, and cancelled subscriptions.

### 3. Renewal Tracking
- Monitor upcoming subscription renewal dates.
- View payment amounts and billing cycles.
- Keep track of approaching renewals.
- Support free-trial expiration tracking in a future version.

### 4. Spending Analytics
- View category-wise spending.
- Analyze monthly and annual expenses.
- Identify high-cost subscriptions.
- Understand recurring spending patterns.

### 5. User Authentication
- User registration and login.
- Secure password hashing.
- Protected application routes.
- Individual user accounts and subscription records.

### 6. Future Smart Features
- Gmail-based subscription detection.
- AI-powered spending insights.
- Subscription usage tracking.
- Smart savings recommendations.

---

## Technology Stack

### Frontend
- React
- TypeScript
- Vite
- React Router
- Lucide React
- Recharts

### Backend
- Node.js
- Express.js
- TypeScript
- REST APIs
- JWT Authentication
- bcrypt
- Zod

### Database
- SQLite
- Prisma ORM

### Development Tools
- Visual Studio Code
- Git and GitHub
- Postman
- Claude AI
- Antigravity

---

## Project Structure

```text
bleed-os/
│
├── client/             # React frontend application
│
├── server/             # Node.js and Express backend
│
├── docs/               # Project documentation
│
├── README.md
└── .gitignore
```

---

## Development Team

This project is being developed collaboratively by two developers.

| Role | Responsibility |
|---|---|
| Person 1 | Frontend Development |
| Person 2 | Backend Development |

Both developers will collaborate on API integration, testing, debugging, and deployment.

---

## Development Approach

Bleed OS is being developed as a functional prototype using a manual-first approach.

The development process will follow these phases:

1. Project setup and architecture.
2. Frontend development.
3. Backend and database development.
4. User authentication.
5. Subscription management.
6. Dashboard and spending calculations.
7. Renewals and analytics.
8. Integration and testing.
9. Final deployment.

Advanced features such as Gmail integration and AI-powered insights will be considered after the core application is functional.

---

## Financial Calculation Logic

Bleed OS normalizes recurring subscription costs into estimated monthly expenses.

| Billing Cycle | Monthly Cost Calculation |
|---|---|
| Weekly | Amount × 52 ÷ 12 |
| Monthly | Amount |
| Quarterly | Amount ÷ 3 |
| Yearly | Amount ÷ 12 |

Only active subscriptions contribute to active recurring-spending totals.

---

## Project Status

**Current Stage:** Initial Project Setup

The project structure and technology stack are being established. Core functionality is planned for implementation.

---

## Future Scope

- Automatic subscription detection through Gmail.
- AI-powered subscription analysis.
- Subscription usage monitoring.
- Intelligent savings recommendations.
- More advanced spending analytics.

---

## Project Vision

Bleed OS aims to make subscription management simpler, smarter, and more transparent.

**Stop subscription bleeding. Start saving smarter.**

---

*Developed as a collaborative software development project.*