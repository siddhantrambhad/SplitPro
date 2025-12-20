# Splitter – Expense Splitting Application

**Splitter** is a comprehensive full-stack expense splitting application designed to manage shared expenses efficiently among friends or groups. The app supports group expenses, multiple splitting options, real-time updates, AI-powered insights, and both individual and automated payment reminders.

---

## 🚀 Technical Stack & Tools

| Component | Technology / Library | Purpose |
|---------|----------------------|---------|
| **Frontend Framework** | Next.js | Server-side rendering, routing, and UI |
| **UI Components & Forms** | ShadCN UI, React Hook Form, Zod | UI elements, form handling, and schema validation |
| **Backend (Real-time DB)** | Convex | Real-time scalable database and backend functions |
| **Authentication** | Clerk | User authentication and account management |
| **State Management & Queries** | React Hooks, Convex React SDK | Data fetching, mutations, and state management |
| **Visualization** | Recharts | Bar charts for expense analytics |
| **Cron Jobs & Workflows** | Inngest | Backend workflow orchestration and scheduled jobs |
| **AI Integration** | Google Gemini AI (`@google/generative-ai`) | Generate spending insights and email content |
| **Email Service** | Resend | Sending payment reminders and insight emails |

---

## ✨ Key Features

- 👥 Group expense management for friends and teams  
- ➗ Multiple expense splitting options (equal, unequal, percentage-based, custom)  
- 🔄 Real-time updates powered by Convex  
- 🔐 Secure authentication and user management with Clerk  
- 🧠 AI-powered spending insights using Google Gemini  
- 📊 Expense analytics and visualizations with Recharts  
- 📧 Individual and automated payment reminder emails via Resend  
- ⏱️ Background jobs and scheduled workflows with Inngest  
- ✅ Type-safe forms and validations using React Hook Form and Zod  

---

## 📁 Project Structure

```text
.
├── app/                    # Next.js App Router
│   ├── page.tsx            # Dashboard & main UI
│   ├── layout.tsx          # Root layout
│   └── globals.css         # Global styles
├── components/             # Reusable UI components
├── convex/                 # Convex schema, queries, and mutations
├── lib/                    # Utilities and configurations
├── inngest/                # Cron jobs & workflow definitions
├── public/                 # Static assets
├── package.json            # Dependencies and scripts
└── README.md               # Project documentation


## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

## 📸 App Interface
![Dashboard](./dashboard.png)
![Group Expenses](./groups.png)



