# EduReach Platform

EduReach Platform is a full-stack college counseling application with a React frontend and a Node.js/Express backend. It includes authentication, an AI chat counselor, and Vapi-based call support.

## 🎥 Project Demo

[![EduReach Demo](https://img.youtube.com/vi/TKtF-8bMUkE/maxresdefault.jpg)](https://www.youtube.com/watch?v=TKtF-8bMUkE)

> Click the image above to watch the full demo.

## Project Structure

```text
edureach-platform/
  client/   # React + Vite frontend
  server/   # Express + TypeScript backend
```

## Features

- Student login and signup
- AI chatbot for college guidance
- Vapi outbound call support
- MongoDB-powered backend
- RAG-based knowledge answering
- Responsive frontend UI

## Tech Stack

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Backend: Node.js, Express, TypeScript
- Database: MongoDB + Mongoose
- AI: LangChain, Google GenAI
- Calling: Vapi
- Auth: JWT

## Prerequisites

- Node.js 20 or later
- npm
- MongoDB connection string
- Google Gemini API key
- Vapi API credentials

## Environment Variables

### Server `.env`

Create `server/.env` with values like:

```env
PORT=5000
MONGODB_URI_DIRECT=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
GOOGLE_API_KEY=your_google_api_key
VAPI_API_KEY=your_vapi_api_key
VAPI_ASSISTANT_ID=your_vapi_assistant_id
VAPI_PHONE_NUMBER_ID=your_vapi_phone_number_id
```

### Client `.env`

If needed, create `client/.env`:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

## Installation

### Install frontend dependencies

```bash
cd client
npm install
```

### Install backend dependencies

```bash
cd server
npm install
```

## Run the Project

### Start backend

```bash
cd server
npm run dev
```

### Start frontend

```bash
cd client
npm run dev
```

## Build for Production

### Backend

```bash
cd server
npm run build
npm start
```

### Frontend

```bash
cd client
npm run build
npm run preview
```

## Notes

- The backend loads the knowledge base from `server/knowledge-base/edureach-knowledge.txt`.
- If port `5000` is busy, the backend may try the next available port automatically.
- Make sure the Vapi assistant settings in the Vapi dashboard match the language behavior you want.

## GitHub Push

If this folder is your Git repository root, use:

```bash
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

If `origin` already exists, update it instead:

```bash
git remote set-url origin https://github.com/<your-username>/<your-repo>.git
```

## License

This project is for educational use.
