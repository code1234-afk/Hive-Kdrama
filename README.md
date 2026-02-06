# K-Drama Games - Korean Drama Fan Community Platform

A full-stack web application where Korean drama enthusiasts can connect, test their knowledge through flashcard games, and compete in competitions to earn badges.

## Features

### ✨ Core Features
- **User Authentication** - Sign up and login with JWT tokens
- **User Profiles** - Display avatar, bio, favorite drama, and statistics
- **Flashcard Games** - Interactive quiz games about Korean dramas
- **Badge System** - Earn badges based on competition wins
- **Leaderboard** - Compete and see rankings
- **Community** - Connect with other K-drama fans

### 🎮 Game Mechanics
- Multiple-choice flashcard questions
- Real-time scoring
- Difficulty levels (easy, medium, hard)
- Drama-specific categories

### 🏆 Competition System
- Join active competitions
- Track wins and total participations
- Automatic badge awarding
- Competition history

## Project Structure

```
├── client/                 # Next.js Frontend
│   ├── app/
│   │   ├── page.tsx       # Landing page
│   │   ├── login/         # Login page
│   │   ├── register/      # Registration page
│   │   ├── dashboard/     # User dashboard
│   │   ├── play/          # Game page
│   │   └── competitions/  # Competitions page
│   ├── globals.css        # Global styles
│   ├── tailwind.config.js # Tailwind configuration
│   └── package.json
│
└── server/                 # Express Backend
    ├── src/
    │   ├── models/        # Mongoose schemas
    │   │   ├── User.ts
    │   │   ├── Flashcard.ts
    │   │   └── Competition.ts
    │   ├── routes/        # API routes
    │   │   ├── auth.ts
    │   │   ├── users.ts
    │   │   ├── games.ts
    │   │   └── competitions.ts
    │   └── server.ts      # Main server file
    ├── tsconfig.json
    └── package.json
```

## Tech Stack

### Frontend
- **Next.js** - React framework with SSR
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first styling
- **Axios** - HTTP client
- **Zustand** - State management (ready to use)

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JWT** - Authentication
- **Bcryptjs** - Password hashing

## Installation

### Prerequisites
- Node.js (v18+)
- MongoDB (local or Atlas)
- npm or yarn

### Setup

1. **Clone and setup**
   ```bash
   cd "New folder"
   ```

2. **Backend Setup**
   ```bash
   cd server
   npm install
   cp .env.example .env
   # Edit .env with your MongoDB URI and JWT_SECRET
   npm run dev
   ```

3. **Frontend Setup** (in a new terminal)
   ```bash
   cd client
   npm install
   npm run dev
   ```

The app will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Users
- `GET /api/users/:userId` - Get user profile
- `PUT /api/users/:userId` - Update profile
- `GET /api/users/leaderboard` - Get leaderboard

### Games
- `GET /api/games/flashcards/:count` - Get random flashcards
- `GET /api/games/category/:category` - Get flashcards by category
- `POST /api/games/flashcard` - Create flashcard (admin)

### Competitions
- `GET /api/competitions` - List all competitions
- `GET /api/competitions/:competitionId` - Get competition details
- `POST /api/competitions/:competitionId/join` - Join competition
- `POST /api/competitions/:competitionId/score` - Submit score

## Database Models

### User
```typescript
{
  username: string
  email: string
  password: string (hashed)
  avatar?: string
  bio?: string
  favoriteDrama?: string
  competitionsWon: number
  totalCompetitions: number
  badges: string[]
  createdAt: Date
}
```

### Flashcard
```typescript
{
  question: string
  options: string[]
  correctAnswer: string
  category: string
  difficulty: 'easy' | 'medium' | 'hard'
  dramaName?: string
  createdAt: Date
}
```

### Competition
```typescript
{
  title: string
  description: string
  startDate: Date
  endDate: Date
  participants: ParticipantInfo[]
  winner?: User
  flashcards: Flashcard[]
  status: 'upcoming' | 'active' | 'completed'
  createdAt: Date
}
```

## Future Enhancements

- [ ] Real-time multiplayer games
- [ ] Advanced badge system with tiers
- [ ] Social features (messaging, following)
- [ ] Mobile app
- [ ] Video clips from dramas
- [ ] User-generated content
- [ ] Payment system for premium features
- [ ] AI-powered difficulty adjustment

## Contributing

Feel free to submit issues and enhancement requests!

## License

MIT License - Feel free to use this project for learning and development.

## Support

For questions or issues, please open an issue in the repository.
