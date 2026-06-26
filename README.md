# Apex Airways Reservation System

Apex Airways is a premium, full-stack Air Ticket Booking and Reservation System built using React.js, Node.js, Express.js, MongoDB, Mongoose, JWT Authentication, and Tailwind CSS. The project adopts an MVC folder structure on the backend and features responsive layouts with charts and printable boarding passes.

## Technology Stack

- **Frontend**: React.js (functional components), Tailwind CSS, Axios, React Router DOM, Recharts (Admin charts), React Hot Toast.
- **Backend**: Node.js, Express.js, MongoDB (Atlas or local), Mongoose, JWT (JSON Web Tokens), bcryptjs.
- **Architecture**: MVC on server-side with routing, controllers, models, configuration, and middleware boundaries.

---

## File Structure

```text
air-ticketing/
├── server/
│   ├── config/             # Database connection setup
│   ├── controllers/        # Express handlers (MVC controllers)
│   ├── middleware/         # Auth verification and global errors catcher
│   ├── models/             # User, Flight, Booking, Notification schemas
│   ├── routes/             # REST endpoints route registry
│   ├── utils/              # Seeder scripts
│   ├── .env                # Port, Mongo URL and JWT secret settings
│   ├── package.json
│   └── server.js           # Server startup script
│
├── client/
│   ├── public/             # HTML template and manifest
│   ├── src/
│   │   ├── components/     # App sidebars, headers, layouts
│   │   ├── context/        # React Auth State context providers
│   │   ├── pages/          # Login, Register, Search, Bookings, Dashboard views
│   │   ├── services/       # Axios client-server config and endpoint hooks
│   │   ├── App.jsx         # App router setup
│   │   ├── index.css       # Tailwind base directives and themes CSS
│   │   └── index.js        # React client mount entrypoint
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── .env                # Client env ports
│   └── package.json
│
└── README.md               # User guide documentation
```

---

## Setting Up the Application

### 1. MongoDB Setup
Ensure you have MongoDB running locally (`mongodb://127.0.0.1:27017`) or have a MongoDB Atlas connection string.

### 2. Environment Setup
Review configuration parameters inside `server/.env`:
```ini
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/air_ticketing
JWT_SECRET=jet_airways_super_secret_key_987654321
JWT_EXPIRES_IN=30d
NODE_ENV=development
```

Review client configuration inside `client/.env`:
```ini
REACT_APP_API_URL=/api
```

---

## Installation & Launch Scripts

### Install Backend Dependencies & Seed DB
1. Open your terminal and change into the server folder:
   ```bash
   cd server
   ```
2. Install npm packages:
   ```bash
   npm install
   ```
3. Run the seeder script to populate default admin, users, flights, and announcements:
   ```bash
   npm run seed
   ```
4. Start the server in hot-reload development mode:
   ```bash
   npm run dev
   ```
   *The server runs on http://localhost:5000*

### Install Frontend Dependencies & Start App
1. Open a new terminal window and navigate to the client folder:
   ```bash
   cd client
   ```
2. Install npm packages:
   ```bash
   npm install
   ```
3. Launch the development server:
   ```bash
   npm start
   ```
   *The web client runs on http://localhost:3000*

---

## Default Seeder Credentials

After running `npm run seed`, you can immediately sign in with the following credentials:

### Admin Credentials
- **Email**: `admin@apex.com`
- **Password**: `password123`
- **Actions**: Manage (CRUD) scheduled flights, send notifications to users, check transaction revenue charts, review active users, and check tickets list.

### Customer Traveler Credentials
- **Email**: `traveler@apex.com`
- **Password**: `password123`
- **Actions**: Search scheduled flight routes, book ticket seats (checkout simulation), cancel flight reservations (virtual refund logs), print boarding passes with barcodes, and update passport info.
