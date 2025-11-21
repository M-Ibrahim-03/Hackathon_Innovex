# Women Safety App Backend (Project Shakti)

## 📌 Project Overview

This is the backend for **Project Shakti**, a Women Safety Application. It provides a robust API for user authentication, emergency SOS triggering, real-time location sharing, geofencing, and trip monitoring.

The project is built with **Node.js**, **Express**, and **MongoDB (Mongoose)**. It uses **Twilio** for SMS notifications.

## 🤖 For AI Agents (Context & Architecture)

**If you are an AI assistant (Cursor, Wrap, etc.) reading this codebase, here is what you need to know:**

### 1. Architecture Pattern

- **MVC-ish Structure**: The project follows a standard Controller-Service-Model pattern.
  - **Models (`src/models`)**: Mongoose schemas defining the data structure.
  - **Controllers (`src/controllers`)**: Handle HTTP requests, input validation, and response formatting.
  - **Services (`src/services`)**: Contains the business logic and database interactions. **Crucial**: Controllers should NOT call Models directly; they must go through Services.
  - **Routes (`src/routes`)**: Define API endpoints and map them to controllers.
  - **Middleware (`src/middleware`)**: Handles authentication (`protect`), error handling, and request validation.

### 2. Key Abstractions

- **`dbService.js`**: This is a centralized service for ALL database operations. It abstracts Mongoose calls.
  - _Why?_ To allow for easy swapping of the database provider (e.g., to Supabase) in the future without rewriting controllers.
  - _Rule_: If you add a new feature, add the DB logic here, not in the controller.
- **`smsService.js`**: Handles all SMS interactions via Twilio.

### 3. Authentication

- **JWT (JSON Web Tokens)**: Used for protecting routes.
- **Middleware**: `authMiddleware.js` extracts the token from the `Authorization: Bearer <token>` header, verifies it, and attaches the `user` object to `req.user`.

### 4. Core Features & Data Flow

- **SOS**: User triggers SOS -> Controller calls `dbService.saveSOS` -> Controller calls `smsService.sendBulkSMS` -> Returns success.
- **Location**: Users share location updates -> stored in `Location` collection (upserted per user).
- **Geofence**: Users define polygons. `geofenceService.js` uses `geolib` to check if a point is inside a polygon.
- **Trips**: Users start a trip -> Status tracked in `Trip` collection -> "Alert" status triggers SMS.

---

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (via Mongoose)
- **SMS Provider**: Twilio
- **Authentication**: JWT + bcryptjs
- **Geospatial**: geolib (for point-in-polygon checks)

## 📂 Folder Structure

```
node_backend/
├── src/
│   ├── config/         # DB connection setup
│   ├── controllers/    # Request handlers (Auth, SOS, Location, etc.)
│   ├── middleware/     # Auth protection, Error handling
│   ├── models/         # Mongoose Schemas (User, SOS, Trip, etc.)
│   ├── routes/         # API Route definitions
│   └── services/       # Business logic & DB abstraction (dbService, smsService)
├── scripts/            # Utility scripts (e.g., test_routes.js)
├── server.js           # Entry point
├── .env                # Environment variables
└── package.json        # Dependencies
```

## 🚀 Setup & Run

### Prerequisites

- Node.js installed
- MongoDB running (local or Atlas)
- Twilio Account (SID, Auth Token, Phone Number)

### Installation

1. **Clone & Install**:

   ```bash
   npm install
   ```

2. **Environment Variables**:
   Create a `.env` file in the root:

   ```env
   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/women_safety
   JWT_SECRET=your_super_secret_key
   NODE_ENV=development

   # Twilio
   TWILIO_ACCOUNT_SID=your_sid
   TWILIO_AUTH_TOKEN=your_token
   TWILIO_PHONE_NUMBER=+1234567890
   ```

3. **Run Server**:

   ```bash
   # Development (with nodemon)
   npm run dev

   # Production
   npm start
   ```

## 🔗 API Endpoints Summary

### Auth (`/api/auth`)

- `POST /register`: Create account
- `POST /login`: Login & get JWT

### SOS (`/api/sos`)

- `POST /trigger`: Send SOS alert to contacts (Protected)
- `POST /sms-trigger`: Fallback trigger (Public/Special)

### Contacts (`/api/contacts`)

- `POST /add`: Add emergency contact
- `GET /:userId`: Get contacts

### Location (`/api/location`)

- `POST /share`: Update current location
- `GET /:userId/latest`: Get user's last location

### Geofence (`/api/geofence`)

- `POST /create`: Create a safe zone
- `POST /check`: Check if inside/outside (triggers alerts)

### Trips (`/api/trips`)

- `POST /start`: Start a monitored trip
- `POST /end`: Mark trip as safe
- `POST /alert`: Report missed check-in
