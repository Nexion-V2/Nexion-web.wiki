# 💬 API Documentation

## 🔐 Authentication
| Method | Endpoint | Description |
|---------|-----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login with email/password |
| GET | `/api/auth/profile` | Get logged-in user info |
| POST | `/api/auth/logout` | Logout user |
| POST | `/api/auth/forgot-password` | Send password reset OTP |
| POST | `/api/auth/reset-password` | Reset password via OTP |

---

## 💭 Messaging
| Method | Endpoint | Description |
|---------|-----------|-------------|
| GET | `/api/chat/conversations` | Fetch user conversations |
| POST | `/api/chat/message` | Send a message |
| DELETE | `/api/chat/message/:id` | Delete a message |
| GET | `/api/chat/message/:id` | Get message details |

---

## 👤 Profile
| Method | Endpoint | Description |
|---------|-----------|-------------|
| GET | `/api/profile/me` | Get profile data |
| PATCH | `/api/profile/avatar` | Update profile avatar |
| PATCH | `/api/profile/settings` | Update user settings |

---

## 🧠 AI & Bots
| Method | Endpoint | Description |
|---------|-----------|-------------|
| POST | `/api/ai/summarize` | Summarize PDF or text |
| POST | `/api/ai/translate` | Translate given text |
| POST | `/api/ai/document` | Convert PDF ↔ DOC |
