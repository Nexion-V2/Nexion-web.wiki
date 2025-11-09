# 🧱 Folder Structure

## 🖥️ Frontend (web/)
```
web/
└── src
    ├── app/ (Next.js App Router)
    ├── components/ (UI components for chat, calendar, classroom, etc.)
    ├── context/ (AuthContext, ChatContext, SocketContext)
    ├── redux/ (Redux slices & store)
    ├── services/ (API calls via Axios)
    ├── types/ (TypeScript type definitions)
    ├── hooks/ (Custom hooks)
    ├── utils/ (Formatters, validators, constants)
    ├── ui/ (Reusable shadcn & antd UI components)
    └── middleware.ts
```

## ⚙️ Backend (server/)
```
server/
└── src
    ├── config/ (DB, socket setup)
    ├── controllers/ (Auth, Chat, Profile logic)
    ├── middleware/ (Auth verification, Multer config)
    ├── models/ (User, Message, Conversation schemas)
    ├── routes/ (Auth, Chat, Profile routes)
    ├── sockets/ (Real-time event handlers)
    ├── utils/ (Email, upload, token helpers)
    └── server.ts
```
