# LYNKIT - Professional Recruitment Platform

## Overview
LYNKIT is a skill-based professional recruitment ecosystem that replaces static resumes with dynamic profiles, enabling faster and unbiased hiring through intelligent ranking.

## Architecture
- **Frontend**: React 18
- **Backend**: Node.js + Express
- **Database**: MongoDB
- **Authentication**: JWT

## Features

### For Candidates
- Dynamic professional profiles
- Skills & project portfolio
- Coding platform integration (GitHub, LeetCode, etc.)
- Automatic ranking calculation
- Profile completeness tracking
- Professional networking

### For Recruiters
- Advanced candidate search
- Filter by skills, ranking, experience
- Bookmark candidates
- View detailed profiles
- Compare candidates

### For Admins
- User management
- Platform analytics
- Monitor activity
- Remove fake profiles

## Setup Instructions

### Prerequisites
- Node.js (v16+)
- MongoDB (local or Atlas)

### Backend Setup
```bash
cd backend
npm install
# Update .env with your MongoDB URI
npm run dev
```

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

## API Endpoints

### Authentication
- POST `/api/auth/register` - Register user
- POST `/api/auth/login` - Login
- GET `/api/auth/me` - Get current user

### Profile
- GET `/api/profile/:id` - Get profile
- PUT `/api/profile/update` - Update profile
- POST `/api/profile/follow/:id` - Follow user
- POST `/api/profile/unfollow/:id` - Unfollow user

### Search (Recruiter)
- GET `/api/search/candidates` - Search candidates
- POST `/api/search/bookmark/:id` - Bookmark candidate
- GET `/api/search/bookmarks` - Get bookmarked candidates

### Admin
- GET `/api/admin/users` - Get all users
- DELETE `/api/admin/users/:id` - Delete user
- GET `/api/admin/analytics` - Platform analytics

## Ranking Algorithm
Score calculated based on:
- Skills count (5 points each)
- Projects (10 points each)
- Certifications (8 points each)
- Coding profiles (7 points each)
- Followers (3 points each)
- Experience (6 points each)

## Security
- Password hashing with bcrypt
- JWT authentication
- Role-based access control
- Protected routes

## Future Enhancements
- AI-based resume scoring
- Interview scheduling
- Company job postings
- Messaging system
- Verified badges
- Skill endorsements
- Dark mode

## License
MIT
