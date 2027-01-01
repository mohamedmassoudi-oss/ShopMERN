

# ShopMERN — MERN Stack E-Commerce Platform

A full-stack e-commerce web application developed using the MERN stack (MongoDB, Express.js, React.js, and Node.js).

## Project Overview

ShopMERN is an online shopping platform that allows customers to browse products, manage their shopping cart, place orders, and track their purchases. It also includes an administration panel for managing the store.

## Technologies Used

- **Frontend:** React.js, Vite
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Authentication:** JWT
- **Other tools:** Git, GitHub, npm

## Main Features

### Customer Features
- Browse and search products.
- View product details.
- Add and remove products from the shopping cart.
- Register and log in.
- Place orders.
- View order history.

### Admin Features
- Admin dashboard.
- Manage products.
- Manage orders.
- Manage store data.

## Project Structure

```text
ShopMERN/
├── backend/
│   ├── server.js
│   └── ...
├── frontend/
│   └── ...
├── package.json
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/mohamedmassoudi-oss/ShopMERN.git
cd ShopMERN
```

### 2. Install dependencies

```bash
npm install
npm run install-all
```

### 3. Configure environment variables

Create a `.env` file inside the `backend` folder using `backend/.env.example` as a template.

Configure your MongoDB connection URI and the other required environment variables.

**Important:** Never share your private `.env` file or database credentials.

### 4. Run the backend

```bash
npm run backend
```

Backend URL: `http://localhost:5000`

### 5. Run the frontend

Open another terminal:

```bash
npm run frontend
```

Frontend URL: `http://localhost:5173`

## Database

The application uses MongoDB. You need a working MongoDB connection configured in the backend environment variables.

## Author

**Mohamed Massoudi**

GitHub: https://github.com/mohamedmassoudi-oss

