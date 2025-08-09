# 🛒 ShoppyGlobe API

A RESTful API built with **Node.js**, **Express**, and **MongoDB** to manage users, products, and carts with **JWT authentication**.

---

## 📌 Features
- **User Authentication**
  - Register new users
  - Login and receive a JWT token
- **Products**
  - Create, Read, Update, Delete products
- **Cart**
  - Add items to cart
  - Remove items from cart
  - View user cart
- **JWT Protected Routes** for cart operations

---

## 🛠️ Tech Stack
- Node.js
- Express.js
- MongoDB (Mongoose)
- JSON Web Token (JWT)
- bcrypt.js for password hashing

---

## 📂 Project Structure
src/
├── config/ # Database configuration
├── controllers/ # Route logic
├── middleware/ # Auth middleware
├── models/ # Mongoose schemas
├── routes/ # API endpoints
index.js # App entry point


---

## ⚙️ Installation

### 1. Clone the repository

git clone https://github.com/pallavi-vats/shoppyglobe-main.git
cd shoppyglobe-main

### 2. Install dependencies
npm install

### 3. Create .env file
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/shoppyglobe
JWT_SECRET=your_jwt_secret_here

### 4. Start the server

npm run dev