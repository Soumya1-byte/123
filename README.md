# PaisaPath - Bharat's Finance School 🇮🇳

A comprehensive bilingual (Hindi + English) financial literacy platform designed for Tier 2 & Tier 3 middle-class Indians to learn financial planning, savings, budgeting, stocks, crypto basics, risk management, and responsible wealth building.

## 🌟 Features

### 📚 Learning Hub
- **Bilingual Content**: Complete Hindi and English support
- **Interactive Lessons**: Budgeting, Saving, Emergency Fund, SIP, Stocks, Crypto, Risk Management
- **Progress Tracking**: Points, badges, streaks, and completion rates
- **Quizzes**: Test your knowledge with interactive quizzes

### 🤖 AI Personal Finance Mentor
- **Personalized Advice**: Based on income, expenses, age, dependents, and goals
- **Risk Assessment**: Automated risk profiling and recommendations
- **Bilingual Support**: Get advice in Hindi or English
- **Smart Recommendations**: SIP plans, emergency fund calculations, asset allocation

### 🧮 Financial Tools
- **SIP Calculator**: Calculate future value of systematic investments
- **EMI Calculator**: Plan your loan EMIs effectively
- **Retirement Calculator**: Plan for your golden years
- **Budget Planner**: 50/30/20 rule implementation

### 📊 Trading Bot (Educational)
- **Automated Trading**: Technical analysis-based crypto trading
- **Real-time Monitoring**: Live trade tracking and signals
- **Risk Management**: Stop-loss and take-profit automation
- **Educational Purpose**: Learn trading concepts safely

### 🎨 Interactive UI
- **Framer Motion Animations**: Smooth, engaging animations throughout
- **Mobile-First Design**: Responsive design for all devices
- **Gamification**: Points, badges, streaks, and leaderboards
- **Modern Design**: Clean, colorful, and intuitive interface

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **Tailwind CSS** for styling
- **Framer Motion** for animations
- **React Router** for navigation
- **i18next** for internationalization
- **Axios** for API calls

### Backend
- **Node.js** with Express
- **MongoDB** with Mongoose
- **JWT** authentication with refresh tokens
- **OpenAI** integration for AI mentor
- **Technical Indicators** for trading bot

### Trading Bot
- **Binance API** integration
- **Technical Analysis** (RSI, MACD, EMA, ADX, VWAP)
- **Automated Risk Management**
- **Real-time Price Monitoring**

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud)
- OpenAI API key (optional, for AI mentor)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd paisapath-platform
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Environment Setup**
   
   Create `.env` file in the `backend` directory:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/paisapath
   JWT_SECRET=your_jwt_secret_key_here
   JWT_REFRESH_SECRET=your_refresh_secret_key_here
   OPENAI_API_KEY=your_openai_api_key_here
   NODE_ENV=development
   ```

4. **Start MongoDB**
   ```bash
   # If using local MongoDB
   mongod
   ```

5. **Seed the database**
   ```bash
   cd backend
   node seedData.js
   ```

6. **Start the application**
   ```bash
   # From root directory
   npm run dev
   ```

   This will start:
   - Backend server on `http://localhost:5000`
   - Frontend development server on `http://localhost:3000`

## 📱 Usage

### Getting Started
1. **Register**: Create an account with your preferred language (Hindi/English)
2. **Complete Profile**: Add your financial information for personalized advice
3. **Start Learning**: Begin with budgeting basics and progress through modules
4. **Use Tools**: Calculate SIP returns, EMI amounts, and plan your budget
5. **AI Mentor**: Get personalized financial advice based on your profile
6. **Trading Bot**: Learn about automated trading (educational purpose only)

### Language Switching
- Click the language toggle (🌐) in the navigation bar
- All content, including lessons and AI responses, will switch languages
- Your language preference is saved to your profile

### Learning Path
1. **Budgeting Basics** → Learn the 50/30/20 rule
2. **Emergency Fund** → Build your financial safety net
3. **SIP & Mutual Funds** → Start systematic investing
4. **Stock Market** → Understand equity investments
5. **Cryptocurrency** → Learn about digital assets
6. **Risk Management** → Protect your investments

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh access token

### User Management
- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update user profile
- `GET /api/user/dashboard` - Get dashboard data

### Learning
- `GET /api/lessons` - Get lessons (with category filter)
- `GET /api/lessons/:id` - Get specific lesson
- `GET /api/quiz/lesson/:lessonId` - Get quiz for lesson
- `POST /api/quiz/submit` - Submit quiz answers

### Financial Tools
- `POST /api/calculator/sip` - SIP calculator
- `POST /api/calculator/emi` - EMI calculator
- `POST /api/calculator/retirement` - Retirement calculator
- `POST /api/calculator/budget` - Budget planner

### AI Mentor
- `POST /api/ai/mentor` - Get personalized financial advice

### Trading Bot
- `GET /api/trading/start` - Start trading bot
- `GET /api/trading/stop` - Stop trading bot
- `GET /api/trading/open-trades` - Get open trades
- `GET /api/trading/history` - Get trade history
- `GET /api/trading/signals` - Get trading signals

## 🎯 Key Features Explained

### Bilingual Support
- Complete Hindi and English translations
- Dynamic language switching
- Culturally appropriate financial advice
- Local currency formatting (₹)

### Gamification
- **Points System**: Earn points for completing lessons and quizzes
- **Badges**: Unlock achievements for milestones
- **Streaks**: Maintain daily learning streaks
- **Progress Tracking**: Visual progress indicators

### AI Financial Mentor
- Analyzes your financial profile
- Provides personalized budget recommendations
- Suggests optimal SIP amounts
- Calculates risk scores
- Warns against risky financial behavior
- Responds in your preferred language

### Trading Bot Features
- **Technical Analysis**: Uses RSI, MACD, EMA, ADX, VWAP indicators
- **Risk Management**: Automatic stop-loss and take-profit
- **Multiple Pairs**: Monitors top gainers and losers
- **Real-time Updates**: Live price monitoring and trade updates
- **Educational Focus**: Learn trading concepts safely

## ⚠️ Important Disclaimers

### Trading Bot
- **Educational Purpose Only**: Do not use real money
- **High Risk**: Cryptocurrency trading involves significant risk
- **No Financial Advice**: This is for learning purposes only
- **Simulated Environment**: Use paper trading or demo accounts

### AI Mentor
- **General Advice**: Not personalized financial planning
- **Educational Content**: Supplement, don't replace professional advice
- **Risk Awareness**: All investments carry risk
- **Local Regulations**: Follow Indian financial regulations

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Target Audience**: Tier 2 & Tier 3 middle-class Indians
- **Mission**: Financial literacy for Bharat
- **Vision**: Empowering every Indian with financial knowledge
- **Values**: Education, Accessibility, Cultural Sensitivity

## 📞 Support

For support, email support@paisapath.com or join our community discussions.

---

**Made with ❤️ for Bharat's Financial Future**# 123
