# Local B Connect

### Local Business Service Booking Platform

Local B Connect is a MERN-stack web application designed to connect customers with local service providers. It allows users to discover services, book appointments, communicate with providers and manage their bookings through a web interface.

## Features

- **User Authentication:** Registration and login with JWT-based authentication.
- **Service Discovery:** Browse and filter available local services.
- **Service Management:** Providers can add, update and delete their services.
- **Appointment Booking:** Book available service slots and manage appointments.
- **Provider Dashboard:** View bookings and confirm or reject requests.
- **Real-Time Messaging:** Communication between users and service providers using Socket.IO.
- **Reviews and Ratings:** Users can submit reviews and ratings for services.
- **Image Uploads:** Upload service and profile-related images.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite, Bootstrap |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Real-Time Communication | Socket.IO |
| HTTP Client | Axios |
| File Uploads | Multer |

## Project Structure

```text
Local-B-Connect/
├── Local-B-Connect-mini-project-main/
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── pages/
│   │   │   ├── App.jsx
│   │   │   └── main.jsx
│   │   └── package.json
│   │
│   └── backend/
│       ├── controllers/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       ├── uploads/
│       ├── server.js
│       └── package.json
│
└── README.md
```

## Prerequisites

- Node.js
- npm
- MongoDB (local installation or MongoDB Atlas)
- Git

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/MDRuhansgr/Local-B-Connect-mini-project-main.git

cd Local-B-Connect-mini-project-main
```

### 2. Configure the Backend

```bash
cd Local-B-Connect-mini-project-main/backend
npm install
```

Create a `.env` file in the backend directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_secret
```

Start the backend:

```bash
npm start
```

### 3. Configure the Frontend

Open another terminal:

```bash
cd Local-B-Connect-mini-project-main/frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## API Modules

The backend provides API routes for:

- Authentication
- Services
- Bookings
- Chat

## Screenshots

Add screenshots of the application interface here to demonstrate its functionality.

## Future Improvements

- Improve application security and validation.
- Add automated testing.
- Improve booking and payment workflows.
- Enhance deployment and production configuration.
- Improve documentation and contributor guidelines.

## Author

**Mohammed Ruhan R**

GitHub: [@MDRuhansgr](https://github.com/MDRuhansgr)

---

This project was developed as a web application project to explore full-stack development and local service booking workflows.
