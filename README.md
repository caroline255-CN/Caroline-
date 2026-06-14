# ExamMaster - AI-Powered Exam Preparation Platform

An intelligent, free exam preparation website that helps students study effectively with AI coaching, file uploads, and interactive quizzes.

## Features

- **Free Access**: Students access using their ID or school credentials
- **AI Coach**: Get instant answers and explanations for any question
- **File Management**: Upload unlimited study materials (PDFs, documents, images)
- **Interactive Quizzes**: Auto-generated quizzes from uploaded materials
- **Progress Tracking**: Monitor learning progress and weak areas
- **Study Analytics**: Get insights on study patterns and performance
- **Real-time Collaboration**: Study groups and peer learning

## Tech Stack

### Frontend
- React 18 + TypeScript
- Tailwind CSS for styling
- Redux Toolkit for state management
- Axios for API calls
- Socket.io for real-time features

### Backend
- Node.js + Express
- PostgreSQL for database
- JWT for authentication
- Multer for file uploads
- OpenAI API for AI coaching
- Bull for job queues

### DevOps
- Docker for containerization
- AWS S3 for file storage
- Vercel/Heroku for deployment

## Project Structure

```
ExamMaster/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── store/
│   │   └── App.tsx
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── middleware/
│   │   ├── services/
│   │   └── server.ts
│   └── package.json
├── docker-compose.yml
└── README.md
```

## Getting Started

See individual README files in `frontend/` and `backend/` directories.

## License

MIT - Free for educational use
