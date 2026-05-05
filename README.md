# Hospital Management System

This is a full-stack Hospital Management System consisting of three main modules:
- **Backend**: Node.js & Express server handling APIs, authentication, and database interactions.
- **Frontend**: Patient-facing React setup for booking appointments and viewing hospital information.
- **Dashboard**: Admin/Doctor-facing React setup for managing appointments, adding doctors, etc.

## Prerequisites

- Node.js
- MongoDB

## Installation

Run `npm install` in each of the three directories (`backend`, `dashboard`, `frontend`).

### 1. Backend Setup
Navigate to the `backend` directory, set up your `.env` variables under `config.env` based on your configuration, and start the server.
```bash
cd backend
npm install
npm run dev # or npm start
```

### 2. Frontend Setup
Navigate to the `frontend` directory and start the React application.
```bash
cd frontend
npm install
npm run dev
```

### 3. Dashboard Setup
Navigate to the `dashboard` directory and start the Vite React application.
```bash
cd dashboard
npm install
npm run dev
```

## Contributing
Please make sure to regularly commit your changes and write clear commit messages.
