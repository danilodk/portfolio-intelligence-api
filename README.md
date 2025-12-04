# 📊 Portfolio Intelligence API

> **Intelligent Portfolio Management & Cybersecurity Analysis Platform**
> 
> Production-ready Full Stack REST API for real-time investment tracking, risk analysis, and security auditing of Brazilian financial markets (FIIs, stocks, CDI).

---

## 🎯 Key Features

✅ **Real-time Portfolio Tracking** - Live monitoring of FIIs, stocks, and fixed income investments
✅ **Risk Analysis Engine** - Comprehensive portfolio assessment with risk metrics
✅ **Security Auditing** - Cybersecurity vulnerability scanning and compliance checking
✅ **Brazilian Market Focus** - CDI tracking, FII management, stock portfolio optimization
✅ **RESTful API** - Production-ready endpoints with comprehensive documentation
✅ **Database Optimization** - Efficient SQL queries for large-scale data handling
✅ **Security Best Practices** - Input validation, XSS protection, secure authentication

---

## 🛠️ Tech Stack

### Backend
- **Node.js** + **Express.js** - RESTful API framework
- **Python** - Data analysis and security scanning
- **SQLite / MySQL** - Persistent data storage

### Security & DevOps
- **SSL/TLS** - Encrypted communications
- **JWT Authentication** - Secure token-based auth
- **CORS Protection** - Cross-origin request validation

---

## 📈 API Endpoints

### Portfolio Management
```bash
GET    /api/portfolio          # Get user portfolio
POST   /api/portfolio          # Add investment
PUT    /api/portfolio/:id      # Update investment
DELETE /api/portfolio/:id      # Remove investment
```

### Market Data
```bash
GET /api/market/fii/:ticker    # FII information
GET /api/market/stock/:symbol  # Stock data
GET /api/market/cdi            # CDI rates
```

### Security Analysis
```bash
POST /api/security/scan        # Portfolio security audit
GET  /api/security/report      # Compliance report
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 14+
- Python 3.8+
- MySQL/SQLite3

### Installation
```bash
# Clone repository
git clone https://github.com/danilodk/portfolio-intelligence-api.git
cd portfolio-intelligence-api

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env with your database credentials

# Run database migrations
npm run migrate

# Start server
npm start
```

### Environment Variables
```env
DATABASE_URL=mysql://user:password@localhost:3306/portfolio_db
JWT_SECRET=your_super_secret_key_here
NODE_ENV=production
PORT=3000
```

---

## 💡 Usage Examples

### Add Stock to Portfolio
```javascript
POST /api/portfolio
Content-Type: application/json
Authorization: Bearer YOUR_TOKEN

{
  "type": "stock",
  "symbol": "ITSA4",
  "quantity": 100,
  "purchase_price": 10.50,
  "purchase_date": "2025-01-15"
}
```

### Get Portfolio Risk Assessment
```javascript
GET /api/portfolio/risk-assessment
Authorization: Bearer YOUR_TOKEN

Response:
{
  "total_value": 15234.50,
  "risk_level": "medium",
  "diversification_score": 7.5/10,
  "recommendations": [...]
}
```

---

## 🔒 Security

- ✅ Input validation on all endpoints
- ✅ SQL injection prevention via parameterized queries
- ✅ XSS protection with HTML escaping
- ✅ CSRF tokens for state-changing operations
- ✅ Rate limiting to prevent abuse
- ✅ Regular security audits

---

## 📊 Database Schema

```sql
CREATE TABLE portfolios (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  total_value DECIMAL(12,2),
  last_updated TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE investments (
  id INT PRIMARY KEY AUTO_INCREMENT,
  portfolio_id INT NOT NULL,
  type ENUM('stock', 'fii', 'fixed_income'),
  symbol VARCHAR(10),
  quantity INT,
  purchase_price DECIMAL(10,2),
  current_price DECIMAL(10,2),
  FOREIGN KEY (portfolio_id) REFERENCES portfolios(id)
);
```

---

## 🧪 Testing

```bash
# Run unit tests
npm test

# Run integration tests
npm run test:integration

# Generate coverage report
npm run test:coverage
```

---

## 📈 Performance Optimization

- Database query caching with Redis
- API response compression (gzip)
- Pagination for large datasets
- Connection pooling for database efficiency
- Async/await for non-blocking operations

---

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

---

## 📝 License

MIT License - feel free to use in your projects

---

## 👨‍💻 Author

**Danilo Araujo** | Full Stack Developer
- 🔗 [LinkedIn](https://www.linkedin.com/in/danilo-ara%C3%BAjo-3592501b8/)
- 🐙 [GitHub](https://github.com/danilodk)
- 📧 damdanilo2020@icloud.com

---

**⭐ If you found this project helpful, please consider giving it a star!**
