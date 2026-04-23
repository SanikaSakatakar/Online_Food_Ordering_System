# 🐉 Tuljai Foods — v5 Production Upgrade Guide

## What's New in v5

| Feature | Status | Details |
|--------|--------|---------|
| JWT Refresh Tokens | ✅ | Access token (15m) + Refresh token (7d) with rotation |
| Razorpay Payment | ✅ | Full integration with signature verification + demo mode |
| Socket.IO Real-time | ✅ | Live order status updates for customers and admin |
| Nodemailer Emails | ✅ | Order confirmation + status update emails |
| PDF Invoice | ✅ | Downloadable invoices via PDFKit |
| Recharts Dashboard | ✅ | Area/Bar/Pie charts for revenue, orders, status breakdown |
| Order Status Flow | ✅ | pending → confirmed → preparing → out_for_delivery → delivered |
| API Tests | ✅ | Jest + Supertest tests for auth and order endpoints |
| Transaction Model | ✅ | Full Razorpay payment records in MongoDB |
| Admin Real-time | ✅ | Live new order alerts + sound in admin panel |

---

## Quick Start

### 1. Backend Setup

```bash
cd backend
npm install
```

Edit `.env` with your values:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/tuljai_v5
JWT_SECRET=your_strong_secret_here
JWT_EXPIRE=15m
JWT_REFRESH_SECRET=your_other_strong_secret_here
JWT_REFRESH_EXPIRE=7d
NODE_ENV=development

# Razorpay (get from razorpay.com → Test Mode)
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
RAZORPAY_KEY_SECRET=xxxxxxxxxxxxxxxxxxxx

# Gmail (use App Password, not real password)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_gmail@gmail.com
EMAIL_PASS=your_16_char_app_password
EMAIL_FROM=Tuljai Foods <your_gmail@gmail.com>

CLIENT_URL=http://localhost:3000
```

```bash
npm run dev       # Development with nodemon
npm start         # Production
npm test          # Run Jest tests
```

---

### 2. Frontend Setup

```bash
cd frontend
npm install
npm start
```

---

## Architecture Overview

```
tuljai-v5/
├── backend/
│   ├── config/
│   │   └── db.js                   # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js       # 🆕 + refresh token rotation
│   │   ├── orderController.js      # 🆕 + socket emit + email + PDF
│   │   ├── paymentController.js    # 🆕 Razorpay create + verify
│   │   ├── menuController.js       # unchanged
│   │   ├── dashboardController.js  # unchanged
│   │   └── reviewController.js     # unchanged
│   ├── middleware/
│   │   └── auth.js                 # protect + adminOnly + optionalAuth
│   ├── models/
│   │   ├── User.js                 # bcrypt + lockout
│   │   ├── Order.js                # 🆕 orderNumber + statusHistory + paymentStatus
│   │   ├── MenuItem.js             # unchanged
│   │   ├── Review.js               # unchanged
│   │   ├── RefreshToken.js         # 🆕 JWT refresh token store (TTL indexed)
│   │   └── Transaction.js          # 🆕 Razorpay payment records
│   ├── routes/
│   │   └── index.js                # 🆕 /payment routes added
│   ├── services/
│   │   ├── emailService.js         # 🆕 Nodemailer order + status emails
│   │   └── pdfService.js           # 🆕 PDFKit invoice generator
│   ├── tests/
│   │   ├── auth.test.js            # 🆕 Jest auth validation tests
│   │   └── order.test.js           # 🆕 Jest order validation tests
│   ├── .env                        # environment variables
│   ├── package.json
│   └── server.js                   # 🆕 Socket.IO + HTTP server
│
└── frontend/
    ├── public/
    │   └── index.html
    └── src/
        ├── components/
        │   ├── Header.js
        │   ├── BottomNav.js
        │   ├── MenuCard.js
        │   ├── Spinner.js
        │   ├── ProtectedRoute.js
        │   ├── OrderTracker.js     # 🆕 Real-time stepper tracker
        │   └── PaymentModal.js     # 🆕 Razorpay checkout modal
        ├── context/
        │   ├── AuthContext.js      # 🆕 accessToken + refreshToken
        │   ├── CartContext.js      # unchanged
        │   └── ThemeContext.js     # unchanged
        ├── hooks/
        │   └── useSocket.js        # 🆕 useOrderTracking + useAdminSocket
        ├── pages/
        │   ├── LandingPage.js
        │   ├── LoginPage.js
        │   ├── RegisterPage.js
        │   ├── BrandHome.js
        │   ├── MenuPage.js
        │   ├── CartPage.js
        │   ├── ProfilePage.js
        │   ├── InvoicePage.js
        │   ├── OrderPages.js       # 🆕 Tracker + PDF + Payment
        │   └── AdminPages.js       # 🆕 Recharts + Real-time alerts
        ├── utils/
        │   ├── api.js              # 🆕 Refresh token interceptor
        │   └── helpers.js
        ├── App.js
        └── index.css
```

---

## API Reference

### Auth Endpoints
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/register | — | Register new user |
| POST | /api/auth/login | — | Login → returns accessToken + refreshToken |
| POST | /api/auth/refresh | — | Exchange refresh token for new tokens |
| POST | /api/auth/logout | — | Revoke refresh token |
| GET | /api/auth/me | 🔒 | Get current user |
| PUT | /api/auth/profile | 🔒 | Update profile |
| PUT | /api/auth/change-password | 🔒 | Change password |

### Payment Endpoints
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/payment/create-order | optional | Create Razorpay order |
| POST | /api/payment/verify | optional | Verify payment signature |
| GET | /api/payment/transaction/:orderId | 🔒 | Get transaction details |
| GET | /api/payment/key | — | Get Razorpay public key |

### Order Endpoints
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/orders | optional | Place order |
| GET | /api/orders/my-orders | 🔒 | User's order history |
| GET | /api/orders/:id | — | Live order tracking |
| GET | /api/orders/:id/invoice | — | Order JSON for invoice |
| GET | /api/orders/:id/pdf | — | Download PDF invoice |
| PUT | /api/orders/:id/status | 🔒 Admin | Update order status |

---

## Setting Up Razorpay (Test Mode)

1. Go to [razorpay.com](https://razorpay.com) and create an account
2. Navigate to **Settings → API Keys → Test Mode**
3. Generate a Key ID and Key Secret
4. Add to your `.env`:
   ```
   RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxx
   RAZORPAY_KEY_SECRET=xxxxxxxxxxxxxxxxxx
   ```
5. Use these test cards for testing:
   - Card: `4111 1111 1111 1111` | CVV: `123` | Expiry: any future date
   - UPI: `success@razorpay`

> **Demo Mode**: If keys are not configured, the app runs in demo mode — the payment modal simulates success without hitting Razorpay. Great for development.

---

## Setting Up Email (Gmail)

1. Enable 2-Factor Authentication on your Gmail
2. Go to Google Account → Security → App Passwords
3. Generate a 16-character App Password (select "Mail" and "Other")
4. Add to `.env`:
   ```
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=xxxx xxxx xxxx xxxx  (the 16-char app password)
   ```
5. Emails are sent on:
   - Order placement (to customer's email if provided)
   - Status updates (confirmed, preparing, out_for_delivery, delivered, cancelled)

> **Graceful Degradation**: If email is not configured, orders still work — email failures are logged but never crash the server.

---

## Socket.IO Events

| Event | Direction | Description |
|-------|-----------|-------------|
| `join_order` | Client → Server | Customer joins order room |
| `join_admin` | Client → Server | Admin joins admin room |
| `new_order` | Server → Admin | Fired when new order is placed |
| `order_status_update` | Server → All | Fired when admin updates status |

---

## Running Tests

```bash
cd backend
npm test
```

Tests cover:
- Registration input validation (name, mobile, password)
- Login validation and credential checking
- Order validation (brand, name, mobile, items, total)
- Business logic (order numbering, totals)

---

## Deployment Checklist

### Backend (e.g. Railway / Render / VPS)
- [ ] Set all `.env` variables as platform environment variables
- [ ] Change `JWT_SECRET` and `JWT_REFRESH_SECRET` to long random strings
- [ ] Set `NODE_ENV=production`
- [ ] Set `CLIENT_URL` to your frontend domain
- [ ] Use MongoDB Atlas instead of local MongoDB
- [ ] Enable HTTPS on your domain

### Frontend (e.g. Vercel / Netlify)
- [ ] Update `api.js` `getBase()` to point to your production API URL
- [ ] Run `npm run build` and deploy the `build/` folder
- [ ] Configure environment variable `REACT_APP_API_URL` (optional)

### Generate Strong Secrets
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

---

## Resume-Worthy Feature Summary

This project demonstrates:

**Backend**
- JWT authentication with refresh token rotation and blacklisting
- Role-based access control (User / Admin) via middleware
- Razorpay payment integration with HMAC-SHA256 signature verification
- Real-time WebSocket communication via Socket.IO
- Email notifications using Nodemailer (order + status updates)
- PDF invoice generation using PDFKit (server-side rendering)
- MongoDB aggregation pipelines for analytics
- Input validation, rate limiting, security headers
- API test suite with Jest + Supertest

**Frontend**
- Automatic access token refresh with request queuing
- Real-time order status tracker (Socket.IO)
- Interactive payment modal (Razorpay Checkout)
- Recharts dashboard (AreaChart, BarChart, PieChart)
- Responsive mobile-first UI
- Role-based route protection
