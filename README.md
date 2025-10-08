# 🚀 Cryptocurrency Trading Platform

A full-stack cryptocurrency trading platform similar to Binance, built with Spring Boot backend and React frontend. Trade cryptocurrencies, manage your portfolio, and track market movements in real-time.

![Java](https://img.shields.io/badge/Java-17%2B-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.4-brightgreen)
![React](https://img.shields.io/badge/React-18.2-blue)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)

## ✨ Features

### 🔐 Authentication & Security
- JWT-based authentication with 24-hour token expiration
- Two-factor authentication (2FA) via email OTP
- Secure password reset functionality
- Role-based access control (USER, ADMIN)
- Email verification system

### 💰 Trading & Portfolio
- **Buy/Sell cryptocurrencies** with real-time market data
- **Portfolio management** with profit/loss tracking
- **Order management** (Pending, Filled, Cancelled)
- **Asset tracking** with purchase history
- **Watchlist** for favorite cryptocurrencies

### 💳 Payment & Wallet
- **Multi-gateway support**: Stripe (USD) and Razorpay (INR)
- **Wallet management** with balance tracking
- **Wallet-to-wallet transfers**
- **Transaction history** with detailed records
- **Withdrawal requests** with admin approval system

### 📊 Market Data & Analytics
- Real-time cryptocurrency data via **CoinGecko API**
- Interactive price charts with **ApexCharts**
- Market trends and historical data
- Search and filter cryptocurrencies

### 🤖 AI Integration
- **AI Chatbot** powered by Google Gemini API
- Get cryptocurrency insights and market information
- Natural language queries about coins and trading

### 👨‍💼 Admin Features
- Withdrawal request management
- Approve/decline user withdrawals
- User management dashboard

## 🏗️ Tech Stack

### Backend
- **Framework**: Spring Boot 3.2.4
- **Language**: Java 17-19
- **Database**: MySQL 8.0
- **Security**: Spring Security + JWT
- **ORM**: Hibernate/JPA
- **Email**: Java Mail Sender
- **Payment**: Stripe, Razorpay
- **APIs**: CoinGecko, Google Gemini

### Frontend
- **Framework**: React 18.2 + Vite
- **State Management**: Redux + Redux Thunk
- **Routing**: React Router v6
- **Styling**: Tailwind CSS
- **UI Components**: Radix UI, shadcn/ui
- **Charts**: ApexCharts, Recharts
- **Forms**: React Hook Form + Yup/Zod
- **HTTP Client**: Axios

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Java JDK 17 or higher**
- **Maven 3.6+**
- **Node.js 16+ and npm**
- **MySQL 8.0+**
- **Git**

### Required API Keys

You'll need to obtain API keys from:

1. **Stripe** - [https://stripe.com](https://stripe.com) (Payment gateway)
2. **Razorpay** - [https://razorpay.com](https://razorpay.com) (Payment gateway)
3. **CoinGecko** - [https://www.coingecko.com/en/api](https://www.coingecko.com/en/api) (Cryptocurrency data)
4. **Google Gemini** - [https://ai.google.dev](https://ai.google.dev) (AI chatbot)
5. **Gmail App Password** - For sending emails (2FA, verification)

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/UDDITwork/Trading-SYSTEM-in-SPRINGBOOT.git
cd Trading-SYSTEM-in-SPRINGBOOT
```

### 2. Backend Setup (Spring Boot)

#### Create MySQL Database

```sql
CREATE DATABASE treading;
```

#### Configure Application Properties

Navigate to `Backend-Spring boot/src/main/resources/`

1. Copy `application.properties.example` to `application.properties`
2. Update the following values:

```properties
# Database Configuration
spring.datasource.password=YOUR_MYSQL_PASSWORD

# Email Configuration (Gmail)
spring.mail.username=YOUR_EMAIL@gmail.com
spring.mail.password=YOUR_GMAIL_APP_PASSWORD

# Payment Gateways
stripe.api.key=YOUR_STRIPE_API_KEY
razorpay.api.key=YOUR_RAZORPAY_KEY
razorpay.api.secret=YOUR_RAZORPAY_SECRET

# External APIs
coingecko.api.key=YOUR_COINGECKO_API_KEY
gemini.api.key=YOUR_GEMINI_API_KEY

# Google OAuth2 (Optional)
spring.security.oauth2.client.registration.google.client-id=YOUR_GOOGLE_CLIENT_ID
spring.security.oauth2.client.registration.google.client-secret=YOUR_GOOGLE_CLIENT_SECRET
```

#### How to Get Gmail App Password

1. Go to your Google Account settings
2. Enable 2-Step Verification
3. Go to Security → App passwords
4. Generate a new app password for "Mail"
5. Use this password in `application.properties`

#### Run Backend Server

```bash
cd "Backend-Spring boot"
mvn clean install
mvn spring-boot:run
```

Backend will start on `http://localhost:5454`

### 3. Frontend Setup (React)

#### Install Dependencies

```bash
cd Frontend-React
npm install
```

#### Configure API Endpoint (Optional)

The frontend is configured to connect to `http://localhost:5454` by default. If you need to change this, update `src/Api/api.js`:

```javascript
export const API_BASE_URL = 'http://localhost:5454'
```

#### Run Frontend Server

```bash
npm run dev
```

Frontend will start on `http://localhost:5173`

## 📖 Usage

### User Flow

1. **Register/Login**: Create an account or login at `http://localhost:5173`
2. **Verify Email**: Enter the OTP sent to your email
3. **Enable 2FA** (Optional): Set up two-factor authentication in profile settings
4. **Add Funds**: Navigate to Wallet → Top Up → Choose payment method
5. **Browse Markets**: View cryptocurrency prices and charts
6. **Add to Watchlist**: Click on coins to add to your watchlist
7. **Place Orders**: Buy or sell cryptocurrencies
8. **Track Portfolio**: View your holdings and profit/loss
9. **Withdraw Funds**: Request withdrawals (requires admin approval)

### Admin Flow

1. Login with admin credentials (set `role=ROLE_ADMIN` in database)
2. Navigate to `/admin/withdrawal`
3. Review withdrawal requests
4. Approve or decline requests

## 🗂️ Project Structure

```
Trading-SYSTEM-in-SPRINGBOOT/
├── Backend-Spring boot/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/zosh/
│   │   │   │   ├── config/          # Security, JWT configuration
│   │   │   │   ├── controller/      # REST API endpoints
│   │   │   │   ├── domain/          # Enums (OrderType, Status, etc.)
│   │   │   │   ├── exception/       # Exception handlers
│   │   │   │   ├── model/           # JPA entities
│   │   │   │   ├── repository/      # Database repositories
│   │   │   │   ├── request/         # Request DTOs
│   │   │   │   ├── response/        # Response DTOs
│   │   │   │   ├── service/         # Business logic
│   │   │   │   └── utils/           # Utility classes
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   └── pom.xml
│
├── Frontend-React/
│   ├── src/
│   │   ├── Admin/               # Admin components
│   │   ├── Api/                 # API configuration
│   │   ├── components/          # Reusable UI components
│   │   ├── pages/               # Page components
│   │   │   ├── Auth/            # Authentication pages
│   │   │   ├── Home/            # Dashboard
│   │   │   ├── Portfolio/       # Portfolio management
│   │   │   ├── StockDetails/    # Coin details & charts
│   │   │   ├── Wallet/          # Wallet management
│   │   │   └── ...
│   │   ├── Redux/               # State management
│   │   │   ├── Auth/
│   │   │   ├── Coin/
│   │   │   ├── Wallet/
│   │   │   ├── Order/
│   │   │   └── ...
│   │   ├── Util/                # Utility functions
│   │   ├── App.jsx              # Main app component
│   │   └── main.jsx             # Entry point
│   ├── public/                  # Static assets
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## 🔑 API Endpoints

### Authentication
- `POST /auth/signup` - Register new user
- `POST /auth/signin` - Login user
- `GET /api/users/profile` - Get user profile

### Wallet
- `GET /api/wallet` - Get user wallet
- `PUT /api/wallet/deposit` - Deposit funds
- `POST /api/wallet/transfer` - Transfer to another wallet

### Orders
- `POST /api/orders/pay` - Create buy/sell order
- `GET /api/orders` - Get user orders
- `GET /api/orders/{orderId}` - Get order details

### Payments
- `POST /api/payment/{paymentMethod}/amount/{amount}` - Create payment order

### Withdrawals
- `POST /api/withdrawal/{amount}` - Request withdrawal
- `GET /api/withdrawal` - Get withdrawal history
- `PATCH /api/admin/withdrawal/{id}/proceed/{accept}` - Admin approve/decline

### Coins
- `GET /api/coins` - Get all cryptocurrencies
- `GET /api/coins/{coinId}` - Get coin details
- `GET /api/coins/search?q={query}` - Search coins

### Assets
- `GET /api/assets` - Get user's portfolio assets
- `GET /api/assets/{assetId}` - Get asset details

## 🛡️ Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Encryption**: BCrypt password hashing
- **CORS Configuration**: Configured for frontend origin
- **SQL Injection Protection**: JPA parameterized queries
- **XSS Protection**: Input validation and sanitization
- **Two-Factor Authentication**: Optional 2FA via email
- **Secure Payment Processing**: PCI-compliant payment gateways

## 🐛 Troubleshooting

### Backend Issues

**Database connection error**
```bash
# Check MySQL service is running
# Verify database credentials in application.properties
# Ensure database 'treading' exists
```

**Port 5454 already in use**
```bash
# Change port in application.properties
server.port=8080
```

### Frontend Issues

**API connection error**
```bash
# Ensure backend is running on port 5454
# Check API_BASE_URL in src/Api/api.js
```

**npm install fails**
```bash
# Clear npm cache
npm cache clean --force
# Delete node_modules and package-lock.json
# Run npm install again
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open-source and available for educational purposes.

## 📧 Contact

For questions or support, please open an issue in the GitHub repository.

## 🙏 Acknowledgments

- [CoinGecko](https://www.coingecko.com) for cryptocurrency data
- [Stripe](https://stripe.com) and [Razorpay](https://razorpay.com) for payment processing
- [Google Gemini](https://ai.google.dev) for AI capabilities
- [shadcn/ui](https://ui.shadcn.com) for beautiful UI components

---

**⚠️ Disclaimer**: This is a demo trading platform for educational purposes. Do not use it for real financial transactions without proper security audits and compliance measures.

**Made with ❤️ by the Trading Platform Team**

