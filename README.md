# 🚀 LeadWise – AI-Powered CRM Dashboard

\<p align="center">
&#x20; \<strong>Manage Leads. Understand Customers. Make Smarter Sales Decisions.\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)" />
&#x20; \<img src="[https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge\&logo=nodedotjs\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Express.js-Backend-000000?style=for-the-badge&logo=express&logoColor=white](https://img.shields.io/badge/Express.js-Backend-000000?style=for-the-badge\&logo=express\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge\&logo=mongodb\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/AI-Gemini%20%7C%20OpenAI-8E75B2?style=for-the-badge](https://img.shields.io/badge/AI-Gemini%20%7C%20OpenAI-8E75B2?style=for-the-badge)" />
\</p>

## 📌 Introduction

LeadWise is an AI-powered Customer Relationship Management (CRM) platform developed using the MERN stack (MongoDB, Express.js, React.js, and Node.js). It is designed to help businesses manage customer information, track sales opportunities, organize follow-up activities, and make data-driven sales decisions.

The platform integrates AI-powered lead scoring, customer note sentiment analysis, email generation, sales forecasting, and an intelligent chat assistant. It helps sales teams understand customer engagement, prioritize important leads, and manage their sales pipeline more effectively.

LeadWise supports Google Gemini and OpenAI integrations, along with a built-in rule-based engine that allows its AI-related features to operate without an external API key.

## 🔍 Research Gap

Traditional CRM platforms primarily focus on storing customer information, managing contacts, and tracking sales activities. However, identifying high-potential leads, understanding customer sentiment, predicting sales opportunities, and deciding the next follow-up action can still require considerable manual effort.

Many CRM workflows also lack accessible AI-assisted recommendations and integrated communication tools. LeadWise addresses these limitations by combining lead scoring, sentiment analysis, sales forecasting, email generation, and conversational sales assistance in a single platform.

## 🎯 Problem Statement

To develop an intelligent CRM dashboard that centralizes customer relationship management, automates lead prioritization, analyzes customer sentiment, assists with sales communication, and provides sales insights through AI-assisted analytics and forecasting.

## 🎯 Project Objectives

- Manage customer leads through a centralized dashboard.
- Automatically calculate lead scores and classify lead priorities.
- Analyze customer notes to identify sentiment.
- Generate professional sales emails using AI.
- Track sales opportunities through a visual pipeline.
- Organize calls, meetings, and follow-up tasks.
- Estimate potential revenue using weighted lead values.
- Provide an AI assistant for sales-related questions.
- Improve sales productivity through actionable insights.

## ✨ Key Features

| Module                 | Description                                                                 |
| ---------------------- | --------------------------------------------------------------------------- |
| 🔐 Authentication      | Secure registration and login using JWT and bcrypt.                         |
| 📊 Dashboard           | Displays revenue forecasts, sales statistics, and AI insights.              |
| 👥 Lead Management     | Create, update, delete, search, filter, and export leads.                   |
| 🤖 AI Lead Scoring     | Scores leads from 0–100 and classifies them as Hot, Warm, or Cold.          |
| 💬 Sentiment Analysis  | Classifies customer notes as positive, neutral, or negative.                |
| ✉️ AI Email Writer     | Generates follow-up, introduction, meeting, proposal, and thank-you emails. |
| 📈 Sales Pipeline      | Visual Kanban board with drag-and-drop stage management.                    |
| 📅 Task Management     | Organizes calls, emails, and meetings by due date.                          |
| 🧠 AI Assistant        | Answers questions using the user's CRM data.                                |
| 🔮 Revenue Forecasting | Estimates potential revenue using weighted lead scores.                     |
| 📁 CSV Export          | Exports lead information for reporting and analysis.                        |

## 🏗️ Implementation Steps

### 1. Requirement Analysis

Identified common CRM challenges, including manual lead prioritization, inefficient follow-ups, limited sales insights, and difficulties managing customer relationships.

### 2. Frontend Development

Developed an interactive React.js dashboard with dedicated pages for authentication, lead management, pipeline tracking, tasks, analytics, and the AI assistant.

### 3. Backend Development

Created REST APIs using Node.js and Express.js to manage users, leads, tasks, dashboard statistics, and AI-related operations.

### 4. Database Integration

Integrated MongoDB with Mongoose to store user accounts, customer leads, tasks, and activity information.

### 5. Authentication and Security

Implemented JWT-based authentication and bcrypt password hashing to protect user accounts and secure CRM operations.

### 6. AI Lead Scoring

Developed a scoring engine that evaluates lead characteristics, including deal value, budget, lead source, pipeline stage, contact details, decision-maker status, and customer notes.

### 7. Sentiment Analysis

Implemented sentiment classification to identify positive, neutral, and negative customer feedback from lead notes.

### 8. AI Email Generation

Integrated AI-assisted email generation to help users prepare professional sales communications based on the selected purpose and tone.

### 9. Sales Pipeline and Task Management

Built a Kanban-style sales pipeline and task management functionality to organize customer interactions and follow-up activities.

### 10. AI Assistant and Forecasting

Developed an intelligent assistant that answers sales-related questions using CRM information and implemented weighted pipeline forecasting to estimate potential revenue.

### 11. Testing and Evaluation

Tested authentication, lead management, scoring, sentiment analysis, email generation, task operations, dashboard statistics, and AI fallback functionality.

## 💡 What We Have Built

We have developed LeadWise, a full-stack AI-powered CRM dashboard that simplifies customer relationship management and sales operations. The application allows users to manage leads, track sales opportunities, organize follow-up activities, and monitor business performance through an interactive dashboard.

We implemented an AI-assisted lead scoring system that prioritizes potential customers, sentiment analysis that evaluates customer notes, and an email writer that generates professional sales communications. The platform also includes a visual sales pipeline, revenue forecasting, and an AI chat assistant that answers questions using CRM data.

A key feature of LeadWise is its flexible AI architecture, which supports Google Gemini and OpenAI while providing an offline rule-based engine when external AI services are unavailable.

## 🔄 Application Workflow

1. 🔐 User registers or logs into the CRM dashboard.
2. 👥 Customer leads are created and managed.
3. 🤖 The system evaluates lead information and generates scores.
4. 🌡️ Leads are classified as Hot, Warm, or Cold.
5. 💬 Customer notes are analyzed for sentiment.
6. 📅 Follow-up calls, emails, and meetings are organized.
7. 📈 Sales opportunities are tracked through the pipeline.
8. ✉️ AI generates emails based on the selected purpose and tone.
9. 🧠 The assistant answers questions using CRM information.
10. 🔮 Dashboard analytics display sales performance and revenue forecasts.

## 🛠️ Technology Stack

| Technology    | Purpose                                              |
| ------------- | ---------------------------------------------------- |
| React.js 18   | Builds the interactive CRM frontend.                 |
| Vite          | Provides frontend development and build tools.       |
| React Router  | Handles application navigation.                      |
| Node.js       | Runs the backend application.                        |
| Express.js    | Develops REST APIs and server-side functionality.    |
| MongoDB       | Stores customer and CRM information.                 |
| Mongoose      | Manages MongoDB data models.                         |
| JWT           | Provides authentication and protected access.        |
| bcryptjs      | Hashes user passwords.                               |
| Recharts      | Visualizes sales analytics and dashboard statistics. |
| Axios         | Handles frontend API communication.                  |
| Google Gemini | Provides optional LLM-powered CRM features.          |
| OpenAI        | Provides an alternative optional LLM integration.    |
| JavaScript    | Implements frontend and backend logic.               |
| CSS3          | Provides responsive dashboard styling.               |

## 🧠 How the AI Works

### 1. AI Lead Scoring

The offline scoring engine evaluates lead information using factors such as pipeline stage, budget, deal value, lead source, decision-maker status, contact completeness, and customer notes.

It generates a score between 0 and 100:

| Score    | Classification |
| -------- | -------------- |
| 65–100   | 🔥 Hot         |
| 40–64    | 🌡️ Warm       |
| Below 40 | ❄️ Cold        |

The system also provides reasons behind the score and recommends a suitable next action.

When an LLM API key is configured, Gemini or OpenAI can generate the lead score, classification, explanations, and recommended action.

### 2. Customer Sentiment Analysis

The system analyzes customer notes and classifies them as positive, neutral, or negative. The offline engine uses keyword-based analysis with negation handling, while the LLM integration provides an alternative classification method.

### 3. AI Email Writer

The email generator prepares sales-related emails based on the selected lead, communication purpose, and preferred tone.

### 4. AI Sales Assistant

The assistant uses CRM information, including leads, tasks, and dashboard statistics, to answer questions such as:

- Who should I call today?
- What is my current revenue forecast?
- Which leads are becoming inactive?
- Which customers should receive follow-ups?

### 5. Revenue Forecasting

The system calculates a weighted pipeline forecast by multiplying each open lead's deal value by its AI score as a probability and summing the results.

### 6. Flexible AI Integration

LeadWise supports two operating modes:

- **Offline Mode:** Uses the built-in rule-based engine without requiring an external API key.
- **LLM Mode:** Uses Google Gemini or OpenAI for AI-assisted operations when a valid API key is configured.

If an external AI request fails, the application can fall back to the offline engine.

## 📂 Project Structure

```text
ai-crm-mern/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── middleware/
│   │   └── auth.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Lead.js
│   │   ├── Task.js
│   │   └── Activity.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── leads.js
│   │   ├── tasks.js
│   │   ├── dashboard.js
│   │   └── ai.js
│   ├── services/
│   │   ├── aiService.js
│   │   └── stats.js
│   ├── seed.js
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── api.js
│   │   └── index.css
│   └── package.json
│
└── README.md
```

## ⚙️ Getting Started

Follow these steps to install and run LeadWise on your local machine.

### 📋 What You Need

Before starting, ensure you have:

- Node.js 18 or newer.
- npm package manager.
- MongoDB Community Server or MongoDB Atlas.
- Visual Studio Code or another code editor.
- Git installed.
- A modern web browser.
- Optional Google Gemini or OpenAI API key.

### 💻 Installation and Setup

**Step 1: Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Navigate to the project**

```bash
cd ai-crm-mern
```

**Step 3: Install backend dependencies**

```bash
cd backend
npm install
```

**Step 4: Configure environment variables**

Create the environment file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure your `.env` file with your MongoDB connection string, JWT secret, and optional AI API key.

Example:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/leadwise
JWT_SECRET=your_long_random_secret
GEMINI_API_KEY=your_gemini_api_key
```

Keep API keys and secrets private. Never upload your actual `.env` file to GitHub.

**Step 5: Load demo data**

```bash
npm run seed
```

This creates a demonstration account:

```text
Email: demo@crm.com
Password: demo123
```

The seed process also creates sample leads and tasks.

**Step 6: Start the backend**

```bash
npm run dev
```

The backend API runs at:

```text
http://localhost:5000
```

**Step 7: Open another terminal and install frontend dependencies**

```bash
cd ai-crm-mern/frontend
npm install
```

**Step 8: Start the frontend**

```bash
npm run dev
```

**Step 9: Open the application**

```text
http://localhost:5173
```

Sign in using the demonstration account created by the seed script.

## 🏭 Production Build

To build the frontend and serve it through the backend:

```bash
cd frontend
npm run build
```

Then start the backend:

```bash
cd ../backend
npm start
```

The application and API are served through port 5000.

## 🔌 API Reference

All routes except authentication require the following authorization header:

```http
Authorization: Bearer <token>
```

| Method              | Endpoint                | Purpose                                      |
| ------------------- | ----------------------- | -------------------------------------------- |
| POST                | `/api/auth/register`    | Creates a user account.                      |
| POST                | `/api/auth/login`       | Authenticates a user.                        |
| GET                 | `/api/auth/me`          | Retrieves the current user.                  |
| GET                 | `/api/leads`            | Retrieves leads with search and filtering.   |
| POST                | `/api/leads`            | Creates a new lead.                          |
| GET                 | `/api/leads/:id`        | Retrieves lead details and history.          |
| PUT                 | `/api/leads/:id`        | Updates lead information.                    |
| PATCH               | `/api/leads/:id/status` | Updates the pipeline stage.                  |
| DELETE              | `/api/leads/:id`        | Deletes a lead and its tasks.                |
| POST                | `/api/leads/:id/notes`  | Adds a customer note.                        |
| GET/POST/PUT/DELETE | `/api/tasks`            | Manages follow-up tasks.                     |
| GET                 | `/api/dashboard`        | Retrieves dashboard statistics and insights. |
| GET                 | `/api/ai/status`        | Checks the active AI provider.               |
| POST                | `/api/ai/score/:id`     | Recalculates an individual lead score.       |
| POST                | `/api/ai/score-all`     | Recalculates all lead scores.                |
| POST                | `/api/ai/email`         | Generates a sales email.                     |
| POST                | `/api/ai/chat`          | Sends a question to the AI assistant.        |
| POST                | `/api/ai/sentiment`     | Analyzes customer note sentiment.            |

## 🧪 Testing and Validation

Test the following application functionalities:

- User registration and login.
- JWT authentication and protected routes.
- Creating, updating, and deleting leads.
- Searching, filtering, sorting, and CSV export.
- AI lead scoring and classification.
- Customer note sentiment analysis.
- AI-generated sales emails.
- Pipeline stage updates.
- Task creation and management.
- Revenue forecasting and dashboard statistics.
- AI assistant responses in offline and LLM modes.

## 📚 Each Learning Module Includes

This project provides practical experience in:

- MERN stack application development.
- Authentication and authorization.
- REST API development.
- MongoDB database management.
- AI integration with Gemini and OpenAI.
- Rule-based scoring and sentiment analysis.
- Sales forecasting and data visualization.
- Customer relationship management.
- Full-stack application architecture.
- Responsive user interface development.

## 🎓 Lessons and Other Courses

Explore additional learning resources and projects related to:

- Full-stack web development.
- Artificial intelligence and large language models.
- Database design and management.
- Business intelligence and analytics.
- Software engineering.
- Customer relationship management.
- API development and application security.

## 🤝 Want to Help?

Contributions, suggestions, and improvements are welcome. You can help enhance LeadWise by improving lead scoring, introducing new AI capabilities, expanding dashboard analytics, optimizing the user experience, and adding integrations with external business tools.

## 🧑‍💻 Contributing

1. Fork the repository.
2. Create a new branch for your feature or improvement.
3. Implement your changes.
4. Test the updated functionality.
5. Commit your changes with a meaningful message.
6. Push the branch to your GitHub repository.
7. Submit a pull request.

## ™️ Trademarks

All product names, company names, logos, and trademarks mentioned in this repository belong to their respective owners. Their use is for identification and educational purposes only.

## 🆘 Getting Help

If you encounter problems while installing, configuring, or using LeadWise, open an issue in the GitHub repository.

When submitting an issue, include:

- A clear description of the problem.
- Steps to reproduce the issue.
- Relevant error messages.
- Screenshots, if applicable.

Never share passwords, JWT tokens, API keys, or other confidential information in an issue.

## 🔮 Future Enhancements

- 📧 Automated email delivery and follow-up tracking.
- 📱 WhatsApp Business API integration.
- 📥 Lead import from CSV and Google Sheets.
- 👥 Role-based access for sales teams and administrators.
- 📊 Advanced sales analytics and reporting.
- 🧠 Machine-learning-based lead scoring using historical won/lost data.
- ☁️ Cloud deployment and scalable infrastructure.

## 🔐 Security and Privacy

LeadWise uses JWT-based authentication and bcrypt password hashing. API keys and database credentials should be maintained in environment variables and excluded from public repositories. Users should avoid storing unnecessary sensitive customer information.

---

\<p align="center">   \<strong>⭐ If you find LeadWise useful, consider giving this repository a star!\</strong> \</p>

\<p align="center">   Built with ❤️ using the MERN Stack and AI. \</p>
