# Beekod - E-Commerce Management Platform

![Beekod Logo](https://raw.githubusercontent.com/emirhanyesildag/Beekod/master/public/logo.png) <!-- Ensure logo path is correct or use a placeholder -->

**Production-Ready E-Commerce Management and Automation Platform**

Beekod is a comprehensive solution designed to streamline e-commerce operations, from inventory management to AI-driven insights and marketplace integrations.

## 🚀 Features

### ✅ Core Capabilities

- **📦 Product Management**
  - Barcode-based product tracking
  - Inventory management with automated alerts
  - Variant support (color, size, etc.)
  - Bulk product operations
  - QR Code generation
- **🛒 Order Management**
  - Order tracking and status updates
  - Automated invoice generation
  - Shipping integration
  - Comprehensive order history
- **🏪 Marketplace Integrations**
  - Trendyol, Hepsiburada, N11, Amazon TR
  - Bulk product synchronization
  - Real-time price and stock updates
  - Live and Test mode support
- **🤖 AI Assistant**
  - Powered by Google Gemini AI
  - Natural Language Processing (NLP) for queries
  - Product description optimization
  - Intelligent sales recommendations
  - Automated daily summary reports
- **📊 Analytics & BI**
  - Interactive dashboard statistics
  - Sales trend visualization
  - Profit margin analysis
  - Inventory forecasting
  - Financial insights
- **📱 Social Media Management**
  - Post scheduling and planning
  - AI-generated social media content
  - Multi-platform support
- **🎥 Video & Model Designer**
  - AI-generated product videos
  - 3D model previews
  - Automated content creation

### ⚡ Performance

- **Code Splitting**: 70% bundle size reduction
- **Caching**: Redis-powered data caching
- **Lazy Loading**: Smooth UI transitions
- **Optimized Queries**: High-performance database interactions

## 🛠️ Technology Stack

### Backend

- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: MySQL 8.0
- **Cache**: Redis
- **AI**: Google Gemini API
- **Email**: Nodemailer

### Frontend

- **Framework**: React 18
- **Build Tool**: Vite
- **Language**: TypeScript
- **Styling**: TailwindCSS
- **Charts**: Recharts
- **State**: React Query
- **Icons**: Lucide React

### DevOps

- **Containerization**: Docker & Docker Compose
- **CI/CD**: GitHub Actions
- **Web Server**: Nginx
- **SSL**: Let's Encrypt ready

## 📋 Requirements

- Node.js 18+
- MySQL 8.0+
- Redis 7+ (Optional, recommended for performance)
- npm or yarn

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/emirhanyesildag/Beekod.git
cd Beekod
```

### 2. Install Dependencies

**Backend:**

```bash
npm install
```

**Frontend:**

```bash
cd BeekodFrontend
npm install
cd ..
```

### 3. Environment Configuration

Create a `.env` file based on `.env.example`:

```bash
cp .env.example .env
```

Key configurations include:

- **Database**: `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`
- **AI Services**: `GEMINI_API_KEY`
- **Security**: `ADMIN_KEY`, `JWT_SECRET`, `SESSION_SECRET`

### 4. Database Setup

```sql
CREATE DATABASE beekod CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
-- Import schema
mysql -u root -p beekod < schema.sql
```

### 5. Build and Launch

**Development:**

```bash
npm run dev
```

**Production:**

```bash
npm run build
npm start
```

## 🐳 Docker Setup

```bash
docker-compose up -d
```

- **Frontend**: <http://localhost:80>
- **Backend**: <http://localhost:3000>

## 📚 API Documentation

Primary endpoints include `/api/products`, `/api/orders`, `/api/analytics`, and `/api/chat`.  
Detailed documentation can be found in `docs/API_ENDPOINTS.md`.

## 🔒 Security

- JWT Authentication
- Rate Limiting
- CORS Protection
- Security Headers
- SQL Injection & XSS Protection

## 🤝 Contributing

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

Distributed under the MIT License.

## 📞 Contact

**Beekod Team** - <support@beekod.com>  
Website: [https://beekod.com](https://beekod.com)

---
*Made with ❤️ by Beekod Team*
