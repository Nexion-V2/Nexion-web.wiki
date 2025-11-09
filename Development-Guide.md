# ⚙️ Development Guide

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/nexion.git
cd nexion
```

### 2️⃣ Install Dependencies
#### Frontend:
```bash
cd web
npm install
```
#### Backend:
```bash
cd server
npm install
```

### 3️⃣ Configure Environment
Create `.env` file in both `/web` and `/server`:

#### Server `.env`
```
MONGO_URI=mongodb+srv://...
JWT_SECRET=your_secret_key
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
```

#### Web `.env.local`
```
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_SOCKET_URL=http://localhost:5000
```

### 4️⃣ Run the Servers
#### Frontend:
```bash
npm run dev
```
#### Backend:
```bash
npm run dev
```

Then visit 👉 **http://localhost:3000**
