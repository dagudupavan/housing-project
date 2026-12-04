# 🏡 Housing Project – Property Booking System

**A Web-Based Housing and Property Booking Management System**

## 🌟 Overview

Housing Project is a property booking management application designed to simplify the process of managing property booking requests and customer information.

The backend is developed using Node.js and Express.js, with MongoDB serving as the database for storing booking information.

The system provides APIs to submit new property bookings and retrieve existing booking records.

## ❗ Problem Statement

Managing property bookings manually can create several challenges:

- Difficulty maintaining customer booking records.
- Time-consuming booking management.
- Risk of losing important customer information.
- Difficulty retrieving previous booking details.
- Lack of centralized booking information.

Traditional manual processes can make property booking management less efficient.

## ✨ Solution

The Housing Project provides a backend-based booking management system that allows users to submit property booking details and store them in a MongoDB database.

It uses REST API endpoints to handle booking submissions and retrieve stored booking information.

## 🎯 Objectives

- 🏡 Simplify property booking management.
- 👥 Store customer information efficiently.
- 📋 Maintain organized booking records.
- ⚡ Provide quick access to booking details.
- 🔗 Connect the application with a database.
- 🚀 Build a foundation for a scalable housing management application.

## 🚀 Key Features

### 🏡 Property Booking Management
Provides an API to receive and save property booking information.

### 👤 Customer Information Management
Stores customer details such as:
- Customer name
- Phone number
- Selected property
- Booking amount
- Booking date

### 📋 Booking Records
Retrieves saved booking information from the MongoDB database.

### 🗄️ MongoDB Database Integration
Uses MongoDB with Mongoose to manage and store booking records.

### 🔗 REST API Integration
Provides HTTP endpoints for booking submission and retrieving booking information.

### ⚙️ Backend Server
Uses Express.js to handle incoming requests and provide API responses.

## 🛠️ Technology Stack

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose

### Middleware
- CORS
- Express JSON Middleware

### Development Tools
- Visual Studio Code
- npm
- Git
- GitHub

## 🏗️ System Architecture

```text
      User / Client
            |
            v
      Application
            |
            v
       REST API
            |
            v
      Express.js
            |
            v
       Mongoose
            |
            v
        MongoDB
            |
            v
     Booking Records
```

## 📂 Project Structure

```text
housing-project/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend-react/
│
├── package.json
├── package-lock.json
└── README.md
```

*Note: The frontend source files were not included in the uploaded project archive.*

## ⚡ Installation Guide

### 1️⃣ Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2️⃣ Navigate to the Project

```bash
cd housing-project
```

### 3️⃣ Install Backend Dependencies

```bash
cd backend
npm install
```

### 4️⃣ Configure MongoDB

Make sure MongoDB is installed and running locally.

The current backend connects to:

```text
mongodb://127.0.0.1:27017/housingDB
```

The database name is:

```text
housingDB
```

### 5️⃣ Start the Backend Server

```bash
npm start
```

The backend server runs at:

```text
http://localhost:5001
```

## 🔌 API Documentation

The backend provides the following API endpoints.

### 1. Test Backend Connection

**Method:** GET

```http
GET /
```

Checks whether the backend server is running.

### 2. Save a New Booking

**Method:** POST

```http
POST /book
```

Example JSON request:

```json
{
  "name": "John",
  "phone": "9876543210",
  "property": "Apartment",
  "amount": "25000",
  "date": "2026-12-04"
}
```

Successful response:

```json
{
  "msg": "Booking saved ✅"
}
```

### 3. Retrieve All Bookings

**Method:** GET

```http
GET /bookings
```

Returns the booking records stored in MongoDB.

## 🗄️ Database Structure

The project uses a MongoDB collection with the following booking fields:

| Field | Description |
|---|---|
| name | Customer name |
| phone | Customer phone number |
| property | Selected property |
| amount | Booking amount |
| date | Booking date |

The booking information is managed through a Mongoose schema.

## 🔄 Application Workflow

1. Start the backend server.
2. Establish a connection with MongoDB.
3. Submit customer booking information.
4. Receive the booking request through the Express API.
5. Store booking details in MongoDB.
6. Retrieve saved bookings using the GET endpoint.

## 🔐 Error Handling

The backend includes basic error handling for booking operations.

- Returns an error response if saving a booking fails.
- Returns an error response if booking records cannot be retrieved.
- Logs database connection errors in the server console.

## 📈 Future Enhancements

The project can be extended with the following features:

- 🏠 Property listing and search.
- 👤 User registration and login.
- 🔑 Secure authentication and authorization.
- 📍 Location-based property search.
- 💳 Online payment integration.
- 📅 Property availability management.
- 📊 Admin dashboard.
- 📱 Responsive mobile application.
- 🔔 Booking confirmation notifications.
- ⭐ Customer reviews and ratings.

## 👨‍💻 Developer

**Dagudu Pavan**

B.Tech Graduate | Aspiring Software Professional | Technology Enthusiast

- GitHub: https://github.com/
- LinkedIn: https://www.linkedin.com/in/dagudu-pavan-13595b291/

## 🏆 Project Domain

- 🏡 Housing and Property Management
- 💻 Web Application Development
- 🗄️ Database Management
- 🔗 Backend Development
- ⚙️ REST API Development

## 📜 License

This project is developed for educational and learning purposes.

---

❤️ **Built with dedication to make property booking management simpler and more efficient.**
