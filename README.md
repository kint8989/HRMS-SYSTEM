# HRMS-SYSTEM
Build a fully functional HRMS where AI is woven into core HR workflows — not bolted on as an afterthought. From onboarding to performance reviews to policy Q&amp;A;, the system should make HR tasks faster, smarter, and less manual.
🚀 AI-Powered HRMS (Full-Stack)
A modern, AI-driven Human Resource Management System designed to automate manual HR tasks, streamline recruitment, and provide intelligent employee insights. Built for the AI-Powered HRMS Assessment.

🛠️ Tech Stack
Frontend: React.js, Tailwind CSS, Lucide Icons

Backend: Python (FastAPI), SQLAlchemy (SQLite)

AI Engine: Groq Cloud (Llama 3.3-70b & Llama 3.1-8b)

Tools: Axios, Vite

🌟 Core Features
1. Employee Directory (Module 1)
Smart Search: Filter employees by name or department.

AI Bio Generation: Automatically generates professional 1-sentence bios using Groq based on employee roles and departments.

2. Recruitment & ATS (Module 2)
5-Stage Pipeline: Track candidates from Applied to Hired/Rejected.

Resume Parsing: Upload a resume (simulation) and let AI extract name and skills.

AI Intelligence Report: Generates a Match %, Top 3 Strengths, Top 2 Gaps, and 5 tailored interview questions for every candidate.

3. Leave & Attendance (Module 3)
Balance Tracker: View approved and pending leave requests with status indicators.

4. Performance Reviews (Module 4)
AI Feedback Analyzer: Analyzes self-ratings and manager feedback to generate balanced performance summaries.

5. Onboarding Assistant (Module 5)
Policy Bot: A specialized AI chatbot that only answers based on company policy documents, preventing hallucinations.

6. HR Analytics (Module 6)
AI Executive Summary: Provides a high-level monthly HR insight report.

🚀 Getting Started
Prerequisites
Python 3.9+

Node.js 18+

Groq API Key (Get it at console.groq.com)

Backend Setup
Navigate to the backend folder: cd backend

Install dependencies: pip install -r requirements.txt

Create a .env file and add: GROQ_API_KEY=your_key_here

Seed the database: python seed.py

Start the server: uvicorn main:app --reload

Frontend Setup
Navigate to the frontend folder: cd frontend

Install dependencies: npm install

Start the app: npm run dev

📝 Design Decisions & AI Prompting
Prompt Grounding: For the Onboarding Bot, I implemented strict system prompting to ensure the AI stays within the provided context.

Workflow Integration: AI features are triggered by user actions (like clicking a brain icon) to keep the HR admin in control while reducing manual work.

⚠️ Known Limitations
Resume parsing currently uses text-based simulation rather than a live OCR PDF parser.

Org Chart is currently a list-based view; a full SVG tree is planned for future updates.
