# Digital Bank Backend

This project is a backend service for a digital banking system built with Node.js, Express, and MongoDB. It integrates with the NIBSS by Phoenix API to handle identity verification, account operations, and interbank transactions.
---

## Tech Stack

- **Runtime**: Node.js (v18+)
- **Framework**: Express.js
- **Database**: MongoDB + Mongoose
- **Auth**: JWT (jsonwebtoken + bcryptjs)
- **External API**: NIBSS by Phoenix (`https://nibssbyphoenix.onrender.com`)
- **Validation**: express-validator
- **Testing**: Jest + Supertest

---

## Project Structure

```
digital-bank-backend/
├── src/
│   ├── config/
│   │   └── database.js          # MongoDB connection
│   ├── controllers/
│   │   ├── auth.controller.js   # Register, login, profile
│   │   ├── account.controller.js
│   │   └── transaction.controller.js
│   ├── middleware/
│   │   ├── auth.middleware.js   # JWT guard, KYC guard
│   │   ├── error.middleware.js  # Central error handler
│   │   └── validation.middleware.js
│   ├── models/
│   │   ├── customer.model.js
│   │   ├── account.model.js
│   │   └── transaction.model.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── account.routes.js
│   │   └── transaction.routes.js
│   ├── scripts/
│   │   ├── nibss-onboard.js     # One-time bank onboarding with NIBSS
│   │   └── seed-identity.js    # Seed test BVN/NIN records
│   ├── services/
│   │   └── nibss.service.js    # All NIBSS API calls (token cached)
│   ├── utils/
│   │   └── jwt.utils.js
│   ├── app.js                  # Express app (no server.listen)
│   └── server.js               # Entry point
├── tests/
│   ├── auth.test.js
│   ├── account.test.js
│   └── transaction.test.js
├── .env.example
├── .gitignore
└── package.json
```

---

## Quick Start

### 1. Clone and Install

```bash
git clone <your-repo>
cd digital-bank-backend
npm install
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit `.env`:

```env
PORT=5001
NODE_ENV=development
MONGODB_URI=mongodb://localhost:5001/health
JWT_SECRET=random
JWT_EXPIRES_IN=7d
NIBSS_BASE_URL=https://nibssbyphoenix.onrender.com
NIBSS_API_KEY=        # filled after step 3
NIBSS_API_SECRET=     # filled after step 3
BANK_CODE=            # filled after step 3
BANK_NAME=            # filled after step 3
```

### 3. Onboard Your Bank with NIBSS (run once)


## HTTP Status Codes

| Code | Meaning |
|------|---------|
| `200` | OK |
| `201` | Created |
| `400` | Bad request / business rule violation |
| `401` | Missing or expired JWT |
| `403` | Forbidden (KYC not done / onboarding incomplete) |
| `404` | Resource not found |
| `409` | Conflict (duplicate email, BVN already linked, etc.) |
| `422` | Validation failed |
| `500` | Internal server error |

---

## Data Privacy & Isolation
* Passwords are hashed using bcrypt
* JWT tokens are used for secure authentication
* Sensitive data (like KYC IDs) is never exposed in responses
* Users can only access their own records (data isolation enforced)
---

## Full Customer Journey

```
1. POST /api/auth/register        — KYC created and verified with NIBSS inline
2. POST /api/accounts/create      — Account created on NIBSS, pre-funded ₦15,000
3. GET  /api/accounts/name-enquiry/:no — Confirm recipient before transfer
4. POST /api/transactions/transfer — Send funds (intra or inter-bank)
5. GET  /api/transactions          — Review transaction history
6. GET  /api/transactions/status/:nibssTxId — TSQ if needed
```
