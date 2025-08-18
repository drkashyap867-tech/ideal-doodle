# 🎯 Ideal Doodle - College Counselling Platform

A comprehensive college counselling platform built with modern web technologies to help students find the perfect college and course.

## ✨ Features

- 🏫 **College Database**: Comprehensive database of colleges across India
- 🔍 **Advanced Search**: Smart search with filters for location, course, and more
- 📊 **Analytics Dashboard**: Data-driven insights and statistics
- 🎓 **Cutoff Ranks**: NEET cutoff information and analysis
- 🔐 **Google Authentication**: Secure sign-in with Google OAuth
- 📱 **Responsive Design**: Mobile-first, modern UI built with Tailwind CSS
- ⚡ **Fast Performance**: Optimized with Vite and React

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern UI framework
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **React Router DOM** - Client-side routing
- **Lucide React** - Beautiful icons

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **Passport.js** - Authentication middleware
- **SQLite** - Lightweight database
- **Express Session** - Session management

### Development Tools
- **ESLint** - Code quality
- **Prettier** - Code formatting
- **VS Code Extensions** - Enhanced development experience

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/drkashyap867-tech/ideal-doodle.git
   cd ideal-doodle
   ```

2. **Install dependencies**
   ```bash
   npm run install:all
   ```

3. **Environment Setup**
   Create `.env` files in both `backend/` and `frontend/` directories:
   
   **Backend (.env)**
   ```env
   PORT=4000
   FRONTEND_URL=http://localhost:4001
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   SESSION_SECRET=your_session_secret
   ```
   
   **Frontend (.env)**
   ```env
   VITE_API_URL=http://localhost:4000
   ```

4. **Start development servers**
   ```bash
   npm start
   ```
   
   This will start both backend (port 4000) and frontend (port 4001)

### Available Scripts

- `npm start` - Start both backend and frontend
- `npm run start:backend` - Start only backend server
- `npm run start:frontend` - Start only frontend dev server
- `npm run install:all` - Install dependencies for all packages

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/google` - Google OAuth sign-in
- `GET /api/auth/google/callback` - OAuth callback
- `GET /api/auth/current-user` - Get current user
- `POST /api/auth/logout` - User logout

### Colleges
- `GET /api/colleges` - Get colleges with pagination and filters
- `GET /api/colleges/:id` - Get specific college details

## 📁 Project Structure

```
ideal-doodle/
├── backend/                 # Node.js backend
│   ├── src/
│   │   ├── config/         # Passport and database config
│   │   ├── controllers/    # Route controllers
│   │   ├── models/         # Data models
│   │   ├── routes/         # API routes
│   │   └── utils/          # Utility functions
│   ├── database/           # SQLite databases
│   └── server.js           # Main server file
├── frontend/               # React frontend
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── context/        # React context providers
│   │   ├── pages/          # Page components
│   │   ├── services/       # API services
│   │   └── styles/         # Global styles
│   └── vite.config.js      # Vite configuration
└── package.json            # Root package configuration
```

## 🔧 Configuration

### Backend Configuration
- **Port**: Configurable via `PORT` environment variable (default: 4000)
- **CORS**: Configured for frontend origin
- **Database**: SQLite with automatic migrations
- **Sessions**: Secure session management

### Frontend Configuration
- **Port**: 4001 (development)
- **API Proxy**: Configured to proxy `/api` requests to backend
- **Routing**: Client-side routing with React Router

## 🚀 Deployment

### Cloudflare Pages (Recommended)
1. Push code to GitHub
2. Connect repository to Cloudflare Pages
3. Set build command: `npm run build:frontend`
4. Set output directory: `frontend/dist`
5. Configure environment variables

### Environment Variables for Production
- `GOOGLE_CLIENT_ID` - Google OAuth client ID
- `GOOGLE_CLIENT_SECRET` - Google OAuth client secret
- `SESSION_SECRET` - Secure session secret
- `FRONTEND_URL` - Production frontend URL

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with modern web technologies
- Designed for educational purposes
- Optimized for performance and user experience

## 📞 Support

For support and questions:
- Create an issue on GitHub
- Contact: [Your Contact Information]

---

**Made with ❤️ for students seeking their ideal college path**
