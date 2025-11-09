# 🧭 Overview

**Project Name:** Nexion  
**Version:** v0.1.0  
**Status:** Under Development (Local Testing)

---

## 🧠 Project Summary
Nexion is a web-based platform that merges a classroom environment with a messenger system. It allows seamless communication between students and teachers while organizing academic activities efficiently. Key features include AI-powered chatbot assistance. The platform aims to enhance collaboration, reduce distractions, and streamline learning processes. Nexion provides a smart, interactive, and organized digital learning experience.

---

## 🎯 Mission
To create an intelligent and efficient digital learning platform that combines communication and classroom management, improving engagement, productivity, and the overall learning experience for students and educators.

---

## ⚙️ Core Features
- 💬 Real-time Messaging (1:1 & Group)
- 🏫 Classroom Management (Assignments, Notes, Discussion)
- 🧠 AI Integration (Chatbot, PDF↔DOC, Summarizer, Translator)
- 📅 Calendar & Productivity Tools
- 👤 Role-based System (Student / Teacher / Admin)
- 🔐 Secure Authentication & Cloud Uploads

---

## 🧩 Tech Stack Overview
| Layer | Technology | Description |
|--------|-------------|-------------|
| **Frontend** | Next.js 15, React 19 | UI & Routing Framework |
| **Styling** | Tailwind CSS v4, Framer Motion, Ant Design | Responsive design & animation |
| **State Management** | Redux Toolkit, React Context | Application state & data sharing |
| **Backend** | Node.js (Express 5), TypeScript | REST API + Socket.io server |
| **Database** | MongoDB | NoSQL data management |
| **Realtime Communication** | Socket.io | Messaging, presence, delivery events |
| **File Upload & Media** | Multer + Cloudinary | User avatars, media attachments |
| **Authentication** | JWT, OAuth (Google & GitHub) | Secure login & access control |
| **AI Integration** | Gemini / OpenAI API | Summarization, translation, chat |
| **Email Service** | Nodemailer | Password reset, notifications |

---

## 🧪 Hosting / Environment
- Local Testing (Development)
- Frontend served via Next.js `dev`
- Backend served via Express `ts-node-dev`
- `.env` required for local config (Mongo URI, JWT secret, OAuth keys)
