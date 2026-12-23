# Spendly — Personal Finance Dashboard

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

## Overview

Spendly is a full-stack personal finance application designed to help users manage expenses, monitor monthly budgets, and analyze spending patterns through an intuitive dashboard.

Built with Next.js and React, the application demonstrates modern full-stack development practices, including server-side rendering, RESTful APIs, dynamic routing, URL-based state management, and persistent local data storage.

## Features

- **Expense Management:** Create, view, edit, and delete expenses.
- **Budget Tracking:** Monitor spending against predefined category budgets.
- **Visual Budget Indicators:** Color-coded progress bars based on spending thresholds.
- **Advanced Filtering:** Filter expenses by month and category using URL search parameters.
- **Monthly Financial Reports:** Compare spending across months and identify spending trends.
- **Category Breakdown:** Analyze spending distribution and percentage shares.
- **Dynamic Calculations:** Automatically calculate totals, budget utilization, and monthly comparisons.
- **Data Persistence:** Store expense records using server-side JSON files.
- **Modern Interface:** Dark-themed dashboard with reusable UI components.
- **Error Handling:** Dedicated loading and error states.

## Technology Stack

| Technology | Purpose |
|---|---|
| Next.js | Full-stack framework and App Router |
| React | Component-based user interface |
| JavaScript | Application logic |
| CSS3 | Styling and visual design |
| Node.js | Server-side operations |
| REST API | Expense management operations |
| JSON | Local data persistence |
| Git & GitHub | Version control |

## Technical Highlights

### Server and Client Components

Separates server-side data fetching and calculations from interactive client-side components.

### URL-Based State Management

Filters are stored in URL search parameters rather than temporary component state, allowing users to refresh, bookmark, and share filtered views.

### Derived Data Architecture

Financial totals, budget percentages, and monthly reports are calculated directly from expense records, maintaining a single source of truth and avoiding redundant stored data.

### Dynamic Server Rendering

Uses Next.js dynamic rendering and `connection()` to ensure financial reports reflect current expense records.

### Budget Monitoring

| Budget Utilization | Status |
|---|---|
| Below 75% | Green — Within budget |
| 75%–99% | Orange — Approaching limit |
| 100% or more | Red — Budget reached or exceeded |

## Project Structure

```text
spendly/
├── app/
│   ├── api/
│   ├── expenses/
│   ├── reports/
│   ├── error.js
│   ├── loading.js
│   ├── globals.css
│   ├── layout.js
│   └── page.js
├── components/
│   ├── BudgetBar.js
│   ├── DeleteButton.js
│   ├── ExpenseForm.js
│   └── Filters.js
├── data/
│   ├── budgets.json
│   └── expenses.json
├── lib/
│   ├── categories.js
│   ├── expenses.js
│   ├── helpers.js
│   └── validate.js
└── public/
```

## Getting Started

### Clone the repository

```bash
git clone https://github.com/matheusado/spendly.git
cd spendly
```

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

### Production Build

```bash
npm run build
npm start
```

## Future Improvements

- Database integration with PostgreSQL or Supabase
- User authentication and authorization
- Customizable monthly budgets
- Interactive financial charts
- Savings goals and financial forecasting
- CSV and PDF report exports
- Cloud deployment with persistent database storage

## Project Background

Developed as part of the Advanced Technologies curriculum at Frontend Simplified (FES Institute), applying modern full-stack software engineering concepts through a practical personal finance application.

The current version uses local JSON-based storage for educational and development purposes. A production deployment would require a persistent storage solution.

## Author

**Matheus Dorneles**

Software Engineer

[GitHub Profile](https://github.com/matheusado)
