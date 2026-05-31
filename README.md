#  SwipeMatch - Tinder for Jobs

**A modern, full-stack job matching platform where recruiters and job seekers swipe to find the perfect fit.**

![Status](https://img.shields.io/badge/status-in%20development-blue)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-green)
![React](https://img.shields.io/badge/React-18%2B-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14%2B-336791)
![License](https://img.shields.io/badge/license-MIT-green)

---

##  Demo

```
Recruiter View                    Job Seeker View
┌─────────────────┐              ┌─────────────────┐
│  Upload Profile │              │  See Job Cards  │
│  Post Job Cards │              │  Swipe Right ♥  │
│  View Matches   │              │  Swipe Left ✕   │
│  Chat Matches   │              │  Get Notified   │
└─────────────────┘              └─────────────────┘
        ↓                               ↓
    ✨ MATCH ✨
        ↓
┌──────────────────────┐
│  Both Swiped Right!  │
│  Start Conversation  │
└──────────────────────┘
```

---

##  Features

### Current (MVP)
- ✅ User authentication (Recruiter & Job Seeker sign-up/login)
- ✅ Profile management with role-based fields
- ✅ Job posting creation (Recruiters)
- ✅ Smart job swiping interface (left = pass, right = like)
- ✅ Real-time match notifications
- ✅ Match history and tracking
- ✅ JWT-based secure authentication
- ✅ RBAC (Role-Based Access Control)
- ✅ PostgreSQL with optimized queries

### Coming Soon 
- 💬 Real-time chat between matches (Socket.io)
- 🔍 Elasticsearch-based smart job recommendations
- 📊 Recruiter analytics dashboard
- 🤖 AI-assisted job matching (Claude AI)
- 📧 Smart notification system (Redis)
- 🔄 Event-driven architecture (Apache Kafka)
- 📱 Mobile app (React Native)
- 🌍 Multi-language support
- 🔐 Video interview integration

---

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Language**: JavaScript (ES6+)
- **Database**: PostgreSQL 14+
- **Authentication**: JWT (JSON Web Tokens)
- **Password Security**: bcrypt
- **Environment**: dotenv

### Frontend
- **Framework**: React 18+
- **State Management**: Redux Toolkit
- **Styling**: CSS3 + responsive design
- **HTTP Client**: Axios
- **Routing**: React Router v6

### DevOps & Tools
- **Version Control**: Git & GitHub
- **Package Manager**: npm/yarn
- **Development**: Nodemon (auto-reload)
- **Testing**: Jest, Supertest (coming soon)
- **API Testing**: Postman / Thunder Client
- **Containerization**: Docker (coming soon)
- **CI/CD**: GitHub Actions (coming soon)

### Cloud Deployment (Future)
- **Hosting**: AWS / Heroku / Railway
- **Database**: AWS RDS
- **Storage**: AWS S3
- **CDN**: CloudFront

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** v18.0.0 or higher ([Download](https://nodejs.org/))
- **npm** v9.0.0 or higher (comes with Node.js)
- **PostgreSQL** v14.0 or higher ([Download](https://www.postgresql.org/))
- **Git** v2.30+ ([Download](https://git-scm.com/))
- **VS Code** or preferred code editor ([Download](https://code.visualstudio.com/))

### Verify Installation:
```bash
node --version       # Should show v18+
npm --version        # Should show v9+
psql --version       # Should show version 14+
git --version        # Should show version 2.30+
```

---

## 🚀 Quick Start

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/tinder-for-jobs.git
cd tinder-for-jobs
```

### 2️⃣ Setup Backend

```bash
cd backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Update .env with your database credentials
# (See Configuration section below)

# Start backend server
npm run dev
# Server will run on http://localhost:5000
```

### 3️⃣ Setup Database

```bash
# Create PostgreSQL database
psql -U postgres

# Inside psql:
CREATE DATABASE tinder_jobs;
\c tinder_jobs

# Load schema (run from project root):
psql -U postgres -d tinder_jobs -f backend/src/config/database.sql

# Verify tables created:
\dt
\q  # Exit psql
```

### 4️⃣ Setup Frontend

```bash
# In a new terminal, from project root
cd frontend

# Install dependencies
npm install

# Start React app
npm start
# App will open on http://localhost:3000
```

### 5️⃣ Verify Everything Works

Open two terminals:

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
# Should show: ✅ Server running on http://localhost:5000
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm start
# Should automatically open http://localhost:3000
```

Visit `http://localhost:3000` in your browser. You should see the SwipeMatch home page! 🎉

---

## ⚙️ Configuration

### Backend `.env` File

Create `backend/.env`:

```env
# Server
PORT=5000
NODE_ENV=development

# Database
DB_USER=postgres
DB_PASSWORD=your_postgres_password
DB_HOST=localhost
DB_PORT=5432
DB_NAME=tinder_jobs

# JWT
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production_12345
JWT_EXPIRE=7d

# CORS
FRONTEND_URL=http://localhost:3000

# Email (optional, for future notifications)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password
```

### Frontend Configuration

API base URL is configured in `frontend/src/config/api.js`:

```javascript
const API = axios.create({
  baseURL: 'http://localhost:5000/api'
});
```

---

## 📁 Project Structure

```
tinder-for-jobs/
│
├── backend/                          # Node.js + Express backend
│   ├── src/
│   │   ├── server.js                # Main entry point
│   │   ├── config/
│   │   │   ├── database.js          # PostgreSQL connection
│   │   │   ├── database.sql         # Database schema
│   │   │   └── constants.js         # App constants
│   │   ├── controllers/             # Business logic
│   │   │   ├── authController.js
│   │   │   ├── jobController.js
│   │   │   ├── swipeController.js
│   │   │   └── matchController.js
│   │   ├── routes/                  # API endpoints
│   │   │   ├── auth.js
│   │   │   ├── jobs.js
│   │   │   ├── swipes.js
│   │   │   └── matches.js
│   │   ├── models/                  # Database queries
│   │   │   ├── User.js
│   │   │   ├── Job.js
│   │   │   └── Swipe.js
│   │   ├── middleware/              # Auth, validation, error handling
│   │   │   ├── auth.js
│   │   │   ├── validate.js
│   │   │   └── errorHandler.js
│   │   └── utils/
│   │       ├── jwt.js
│   │       └── password.js
│   ├── .env                         # Environment variables (don't commit!)
│   ├── .env.example                 # Example env file
│   ├── package.json
│   └── README.md                    # Backend-specific docs
│
├── frontend/                        # React frontend
│   ├── public/
│   ├── src/
│   │   ├── index.js
│   │   ├── App.js
│   │   ├── components/
│   │   │   ├── JobCard.js
│   │   │   ├── LoginForm.js
│   │   │   ├── ProfileForm.js
│   │   │   └── Header.js
│   │   ├── pages/
│   │   │   ├── SwipePage.js
│   │   │   ├── DashboardPage.js
│   │   │   ├── ProfilePage.js
│   │   │   └── LoginPage.js
│   │   ├── store/
│   │   │   └── store.js             # Redux configuration
│   │   ├── config/
│   │   │   └── api.js               # API client
│   │   ├── assets/                  # Images, icons
│   │   └── styles/                  # Global CSS
│   ├── package.json
│   └── README.md                    # Frontend-specific docs
│
├── docs/                            # Documentation
│   ├── API.md                       # API endpoints
│   ├── DATABASE.md                  # Database schema
│   └── DEPLOYMENT.md                # Deployment guide
│
├── .gitignore
├── .env.example
├── README.md                        # This file
└── CONTRIBUTING.md
```

---

## 🔌 API Endpoints

### Authentication
```
POST   /api/auth/register           # Register new user
POST   /api/auth/login              # Login user
POST   /api/auth/logout             # Logout user
GET    /api/auth/me                 # Get current user
```

### Jobs
```
GET    /api/jobs                    # List all active jobs
GET    /api/jobs/:id                # Get specific job
POST   /api/jobs                    # Create new job (Recruiter only)
PUT    /api/jobs/:id                # Update job (Recruiter only)
DELETE /api/jobs/:id                # Delete job (Recruiter only)
```

### Swipes
```
POST   /api/swipes                  # Record a swipe
GET    /api/swipes/history          # Get user's swipe history
```

### Matches
```
GET    /api/matches                 # Get all matches for user
GET    /api/matches/:id             # Get specific match details
PUT    /api/matches/:id/accept      # Accept a match
PUT    /api/matches/:id/reject      # Reject a match
```

### Profiles
```
GET    /api/profiles/:userId        # Get user profile
PUT    /api/profiles/:userId        # Update user profile
```

---

## 🧪 Testing

### Run Backend Tests
```bash
cd backend
npm test                   # Run all tests
npm run test:watch       # Run tests in watch mode
npm run test:coverage    # Generate coverage report
```

### Run Frontend Tests
```bash
cd frontend
npm test                   # Run all tests
npm run test:coverage    # Generate coverage report
```

### Manual API Testing with Postman

1. Import collection: `docs/postman-collection.json`
2. Set environment variables in Postman
3. Test each endpoint

---

## 🐳 Docker Setup (Optional)

### Build Docker Images
```bash
# Backend
cd backend
docker build -t swipematch-backend .
docker run -p 5000:5000 swipematch-backend

# Frontend
cd frontend
docker build -t swipematch-frontend .
docker run -p 3000:3000 swipematch-frontend
```

### Using Docker Compose
```bash
docker-compose up -d
# Services will start on:
# - Frontend: http://localhost:3000
# - Backend: http://localhost:5000
# - Database: localhost:5432
```

---

## 📚 Database Schema

### Users Table
```sql
- id (PRIMARY KEY)
- email (UNIQUE)
- password (hashed)
- user_type (recruiter | job_seeker)
- full_name
- phone
- location
- profile_image_url
- bio
- created_at
- updated_at
```

### Jobs Table
```sql
- id (PRIMARY KEY)
- recruiter_id (FOREIGN KEY → users)
- title
- description
- salary_min / salary_max
- location
- job_type
- required_skills
- experience_years
- posted_at
- is_active
```

### Swipes Table
```sql
- id (PRIMARY KEY)
- from_user_id (FOREIGN KEY → users)
- job_id (FOREIGN KEY → jobs)
- direction (left | right)
- created_at
- UNIQUE(from_user_id, job_id)
```

### Matches Table
```sql
- id (PRIMARY KEY)
- recruiter_id (FOREIGN KEY → users)
- applicant_id (FOREIGN KEY → users)
- job_id (FOREIGN KEY → jobs)
- status (pending | accepted | rejected)
- matched_at
```

---

## 🚨 Troubleshooting

### Issue: "Port 5000 already in use"
```bash
# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Mac/Linux
lsof -ti:5000 | xargs kill -9
```

### Issue: "Cannot connect to database"
- Verify PostgreSQL is running
- Check `.env` credentials are correct
- Run: `psql -U postgres` to verify access

### Issue: "React app not loading"
- Clear browser cache (Ctrl+Shift+Delete)
- Check console for errors (F12)
- Verify backend is running on localhost:5000

### Issue: "npm command not found"
- Node.js didn't install correctly
- Restart your computer
- Reinstall Node.js

---

## 📖 Additional Documentation

- **[API Documentation](./docs/API.md)** - Detailed endpoint docs
- **[Database Guide](./docs/DATABASE.md)** - Schema & queries
- **[Deployment Guide](./docs/DEPLOYMENT.md)** - Deploy to production
- **[Contributing Guidelines](./CONTRIBUTING.md)** - How to contribute
- **[Setup Guide](./COMPLETE_SETUP_GUIDE.md)** - Detailed setup instructions

---

## 🔄 Git Workflow

```bash
# Create a new branch for your feature
git checkout -b feature/your-feature-name

# Make your changes
git add .
git commit -m "feat: add new feature"

# Push to GitHub
git push origin feature/your-feature-name

# Create Pull Request on GitHub
```

---

## 📊 Project Roadmap

### Phase 1: MVP (Current)
- [x] User authentication
- [x] Job posting & browsing
- [x] Swipe mechanism
- [x] Basic matching
- [ ] Profile management

### Phase 2: Enhancement
- [ ] Real-time chat
- [ ] Smart recommendations (Elasticsearch)
- [ ] Analytics dashboard
- [ ] Email notifications
- [ ] Advanced filtering

### Phase 3: Scaling
- [ ] Mobile app (React Native)
- [ ] Video interviews
- [ ] Payment integration
- [ ] Multi-language support
- [ ] AI-powered matching

### Phase 4: Enterprise
- [ ] Admin panel
- [ ] Company verification
- [ ] Integration APIs
- [ ] Custom branding
- [ ] SLA support

---

## 👥 Contributing

We love contributions! Please see our [Contributing Guidelines](./CONTRIBUTING.md) for details.

### How to Contribute:
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 💬 Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/tinder-for-jobs/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/tinder-for-jobs/discussions)
- **Email**: your-email@example.com

---

## 🙏 Acknowledgments

- Thanks to all contributors
- Inspired by Tinder's UX
- Built with ❤️ for job seekers and recruiters everywhere

---

## 📞 Contact

**Your Name**
- Email: [your-email@example.com](mailto:your-email@example.com)
- LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)
- GitHub: [@yourusername](https://github.com/yourusername)

---

## 🎯 Quick Links

- 🌐 [Live Demo](#) (Coming soon)
- 📖 [Full Documentation](./docs)
- 🐛 [Report Bug](https://github.com/yourusername/tinder-for-jobs/issues)
- 💡 [Request Feature](https://github.com/yourusername/tinder-for-jobs/issues)

---

<div align="center">

**Shreya Shrestha**

[⬆ back to top](#-swipematch---tinder-for-jobs)

</div>
