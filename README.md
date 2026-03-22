# SafeHer - Women Safety and Risk Monitoring Application

## 📋 Project Overview

SafeHer is a comprehensive women safety application that provides real-time risk monitoring, emergency SOS alerts, and location-based safety features. The application uses motion sensors, GPS, and behavioral analysis to assess risk levels and provide intelligent safety recommendations.

## 🏗️ Architecture

### Technology Stack

**Backend:**
- **Runtime:** Node.js
- **Framework:** Express.js 5.2.1
- **Database:** SQLite3 with Sequelize ORM 6.37.8
- **Authentication:** JWT tokens + bcryptjs password hashing
- **Validation:** Zod schema validation
- **Security:** Helmet.js, Express Rate Limiter
- **Logging:** Pino HTTP logger
- **Testing:** Jest + Supertest

**Frontend:**
- **HTML5:** Semantic markup
- **CSS3:** Modern responsive design
- **JavaScript:** Vanilla ES6 (no framework)
- **APIs Used:** Geolocation, DeviceMotion, DeviceOrientation, Web Notifications, MediaDevices

### Project Structure

```
backend/
├── config/              # Database and Sequelize configuration
├── controllers/         # Business logic (auth, monitor, device, contacts, SOS, history)
├── middleware/          # Auth, error handling, logging, validation
├── models/              # Sequelize data models (User, Device, Contact, RiskHistory, SOSEvent, PasswordReset)
├── migrations/          # Database schema migrations
├── routes/              # API route definitions
├── utils/               # Helper functions (validators, risk engine, logger)
├── server.js            # Express app initialization
└── package.json         # Dependencies

frontend/
├── html/                # HTML pages (login, device-connect, auto-monitor, index)
├── css/                 # Stylesheets
├── js/                  # JavaScript modules (auth, device, auto-monitor, index)
└── index.html           # Entry point
```

## 🚀 Getting Started

### Prerequisites

- Node.js 14+ and npm 6+
- Python 3.7+ (for frontend HTTP server)
- Modern web browser with sensor support (Chrome/Firefox/Safari)

### Installation & Setup

1. **Clone and navigate to project:**
   ```bash
   cd "d:\R Project"
   ```

2. **Install backend dependencies:**
   ```bash
   cd backend
   npm install
   ```

3. **Configure environment (.env):**
   ```ini
   PORT=5000
   JWT_SECRET=your-super-secret-jwt-key-change-in-production
   DB_PATH=./data/safeher.sqlite
   NODE_ENV=development
   CORS_ORIGIN=http://localhost:5500
   LOG_LEVEL=info
   ```

4. **Initialize database (automatic on first run via Sequelize):**
   ```bash
   # Database and tables are created automatically
   npm start
   ```

5. **Start backend (Terminal 1):**
   ```bash
   cd "d:\R Project\backend"
   npm start
   # Backend runs on http://localhost:5000
   ```

6. **Start frontend (Terminal 2):**
   ```bash
   cd "d:\R Project\frontend"
   python -m http.server 5500
   # Frontend runs on http://localhost:5500
   ```

7. **Access the application:**
   - Open browser and navigate to `http://localhost:5500/html/login.html`

## 📚 API Documentation

### Authentication Endpoints

#### Register User
```
POST /api/auth/register
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "securePassword123"
}

Response: 201 Created
{
  "message": "User registered successfully.",
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": 1,
    "name": "Jane Doe",
    "email": "jane@example.com",
    "createdAt": "2026-03-13T10:00:00Z"
  }
}
```

#### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "jane@example.com",
  "password": "securePassword123"
}

Response: 200 OK
{
  "message": "Login successful.",
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {...}
}
```

#### Get Current User
```
GET /api/auth/me
Authorization: Bearer {token}

Response: 200 OK
{
  "user": {...}
}
```

#### Forgot Password
```
POST /api/auth/forgot-password
Content-Type: application/json

{
  "email": "jane@example.com"
}

Response: 200 OK
{
  "message": "If an account exists with that email, you will receive password reset instructions.",
  "_reset_link": "http://localhost:5500/html/reset-password.html?token=..." (dev only)
}
```

#### Reset Password
```
POST /api/auth/reset-password
Content-Type: application/json

{
  "token": "reset-token-from-email",
  "newPassword": "newSecurePassword456"
}

Response: 200 OK
{
  "message": "Password has been reset successfully. Please login with your new password."
}
```

### Monitoring Endpoints

#### Analyze Risk
```
POST /api/monitor/analyze
Authorization: Bearer {token}
Content-Type: application/json

{
  "latitude": 37.7749,
  "longitude": -122.4194,
  "motionX": 0.5,
  "motionY": 0.3,
  "motionZ": 0.2,
  "heartRate": 75,
  "activityLevel": "Medium",
  "fatigueLevel": 0.3,
  "location": "safe",
  "hour_of_day": 14,
  "timestamp": "2026-03-13T10:00:00Z"
}

Response: 200 OK
{
  "risk_score": 0.3456,
  "riskLevel": "SAFE",
  "explanation": "Risk Assessment: SAFE (Score: 34.6%)\n...",
  "risk_components": {
    "movement": 35.2,
    "location": 10.0,
    "time": 20.0,
    "fatigue": 30.0
  },
  "recommendations": ["🟢 Safe: Continue regular monitoring."]
}
```

### Contact Management Endpoints

#### Add Contact
```
POST /api/contacts/add
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Emergency Contact",
  "phone": "9876543210",
  "email": "contact@example.com",
  "relationship": "Parent"
}

Response: 201 Created
{
  "message": "Contact added successfully.",
  "contact": {...}
}
```

#### Get Contacts
```
GET /api/contacts/
Authorization: Bearer {token}

Response: 200 OK
{
  "contacts": [...]
}
```

#### Delete Contact
```
DELETE /api/contacts/{id}
Authorization: Bearer {token}

Response: 200 OK
{
  "message": "Contact deleted successfully."
}
```

### SOS Endpoints

#### Create SOS Event
```
POST /api/sos/
Authorization: Bearer {token}
Content-Type: application/json

{
  "latitude": 37.7749,
  "longitude": -122.4194,
  "reason": "Feeling unsafe, suspicious activity nearby",
  "emergencyContacts": [1, 2]
}

Response: 201 Created
{
  "message": "SOS event recorded successfully.",
  "sosEvent": {...}
}
```

### Device Endpoints

#### Connect Device
```
POST /api/device/connect
Authorization: Bearer {token}
Content-Type: application/json

{
  "deviceName": "User's iPhone",
  "deviceType": "smartphone",
  "platform": "iOS",
  "permissionsGranted": ["gps", "notification", "motion"]
}

Response: 200 OK
{
  "message": "Device connected successfully.",
  "device": {...}
}
```

#### Get Devices
```
GET /api/device/
Authorization: Bearer {token}

Response: 200 OK
{
  "devices": [...]
}
```

### History Endpoints

#### Get Risk History
```
GET /api/history/?startDate=2026-03-01T00:00:00Z&endDate=2026-03-13T23:59:59Z&limit=100
Authorization: Bearer {token}

Response: 200 OK
{
  "history": [...]
}
```

## 🔐 Security Features

- **JWT Authentication:** Secure token-based authentication with 7-day expiration
- **Password Hashing:** bcryptjs with 10 salt rounds
- **Helmet.js:** HTTP security headers (CSP, X-Frame-Options, etc.)
- **Rate Limiting:** 100 requests/15min, 5 auth requests/15min
- **CORS:** Restrictive origin whitelist
- **Request Size Limits:** 10MB max
- **Input Validation:** Zod schema validation on all endpoints
- **Error Handling:** Centralized error middleware with consistent JSON responses
- **Logging:** Request tracking with unique IDs and user context

## 📊 Risk Assessment Algorithm

The risk engine analyzes four weighted components:

1. **Movement Risk (35%)**: Accelerometer data indicating erratic/aggressive behavior
2. **Location Risk (30%)**: Contextual safety level (safe, moderate, risky, hazard)
3. **Time Risk (25%)**: Hour of day (late night = higher risk)
4. **Fatigue Risk (10%)**: Tiredness level detected from patterns

### Risk Levels

- **SAFE** (0.0-0.4): Low risk, continue regular monitoring
- **RISK** (0.4-0.6): Moderate risk, stay alert
- **ALERT** (0.6-0.8): High risk, immediately inform contacts
- **DANGER** (0.8-1.0): Emergency, use SOS alert

## 🧪 Testing

### Backend Unit Tests

```bash
cd backend
npm test
```

Tests cover:
- Auth (register, login, password reset)
- Risk analysis with various scenarios
- Contact CRUD operations
- SOS event creation
- Risk history retrieval

### Frontend Smoke Tests

```bash
# Install Playwright
npm install -D @playwright/test

# Run tests
npx playwright test
```

Tests cover:
- Login and register flow
- Device permission requests
- Monitor page functionality
- Contact and history modals

## 📋 Known Limitations & Future Improvements

### Current Limitations

1. **Email Integration:** Password reset tokens returned in dev mode only (production requires email service)
2. **Browser Permissions:** Relies on browser's native permission APIs - may not work on older browsers
3. **GPS Accuracy:** Depends on device hardware and signal strength
4. **No Real-time Alerts:** SOS processing is synchronous; consider WebSocket implementation
5. **Offline Support:** No service worker for offline functionality
6. **Mobile App:** Frontend is web-based; native apps recommended for production

### Planned Improvements

- [ ] Real email integration (Nodemailer/SendGrid)
- [ ] WebSocket for real-time SOS notifications
- [ ] Service Worker for offline support
- [ ] Mobile app (React Native)
- [ ] Machine learning for behavior anomaly detection
- [ ] Emergency contact auto-calling
- [ ] Police integration for incident reporting
- [ ] Real-time friend location sharing
- [ ] Audio/Video recording for safety
- [ ] Cloud backup of safety data

## 🎓 Demo Script (2-minute flow)

1. **Register**: Open login page, click "Sign Up", create account with demo@example.com / password123
2. **Device Setup**: Click "Enable GPS", grant permissions for geolocation, motion, notifications
3. **Monitor**: View live risk metrics updating every 3 seconds
4. **Add Contact**: Go to contacts, add emergency contact
5. **Simulate Risk**: Modify location to "hazard", observe risk level increase
6. **SOS**: Click SOS button, see confirmation
7. **History**: View past risk records in history modal

## 📝 API Error Responses

### 400 Bad Request
```json
{
  "message": "Validation error",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email format"
    }
  ]
}
```

### 401 Unauthorized
```json
{
  "message": "Access token is required."
}
```

### 409 Conflict
```json
{
  "message": "User with this email already exists."
}
```

### 500 Internal Server Error
```json
{
  "message": "Internal server error",
  "requestId": "1234567890-abc123"
}
```

## 🔄 Database Schema

### Users Table
- id (INTEGER, PK)
- name (VARCHAR)
- email (VARCHAR, UNIQUE)
- password (VARCHAR, hashed)
- createdAt, updatedAt (TIMESTAMP)

### Devices Table
- id (INTEGER, PK)
- userId (INTEGER, FK)
- deviceName, deviceType, platform
- permissionsGranted (JSON)
- lastSyncedAt (TIMESTAMP)

### Contacts Table
- id (INTEGER, PK)
- userId (INTEGER, FK)
- name, phone, email, relationship (VARCHAR)

### RiskHistory Table
- id (INTEGER, PK)
- userId (INTEGER, FK)
- location, riskLevel (VARCHAR)
- riskScore (FLOAT)
- latitude, longitude (FLOAT)
- details (TEXT, JSON)
- recordedAt (TIMESTAMP, indexed)

### SOSEvents Table
- id (INTEGER, PK)
- userId (INTEGER, FK)
- location, latitude, longitude
- riskLevel, triggerSource (VARCHAR)
- triggeredAt (TIMESTAMP, indexed)

### PasswordResetTokens Table
- id (INTEGER, PK)
- userId (INTEGER, FK)
- token (VARCHAR, UNIQUE)
- tokenExpires (TIMESTAMP)
- isUsed (BOOLEAN)
- createdAt (TIMESTAMP)

## 👥 Development Team

- **Author:** Student Project for Academic Review
- **Version:** 1.0.0 (MVP)
- **Last Updated:** March 2026

## 📄 License

Educational use only. Modify and deploy freely for learning purposes.

## ⚠️ Important Notes

1. **Change JWT_SECRET** in production
2. **Enable HTTPS** in production
3. **Use real email service** for password resets
4. **Rate limits** should be adjusted based on load
5. **Database backups** recommended for production
6. **User data privacy** critical - implement GDPR compliance

---

**For questions or improvements, please contact the developer.**

