# 🛍️ ShopGenius - Full Stack MERN E-Commerce Platform

ShopGenius is a full-stack e-commerce application built using the MERN stack. It provides a complete online shopping experience with secure authentication, product management, shopping cart, order processing, payment integration, and an admin dashboard for managing products and orders.

---

## 🚀 Features

### 👤 User Features
- User Registration & Login
- JWT Authentication
- Browse Products
- Product Details Page
- Add to Cart
- Update Cart Quantity
- Remove from Cart
- Place Orders
- Razorpay Payment Integration
- View Order History
- Responsive UI

### 🛠️ Admin Features
- Secure Admin Login
- Add New Products
- Edit Existing Products
- Delete Products
- Manage Product Images
- View Customer Orders
- Update Order Status
- Dashboard for Product Management

### ⚙️ Backend Features
- RESTful API Architecture
- JWT-based Authentication
- Password Encryption using Bcrypt
- MongoDB Database
- Cloudinary Image Upload
- Razorpay Payment Gateway
- Error Handling Middleware
- Protected Routes

---

# 🏗️ Project Structure

```
ShopGenius/
│
├── frontend/     # Customer Website
├── admin/        # Admin Dashboard
├── backend/      # Express.js API
└── README.md
```

---

# 💻 Tech Stack

## Frontend
- React.js
- Vite
- React Router DOM
- Tailwind CSS
- Axios
- React Toastify
- Google OAuth

## Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- Bcrypt
- Multer
- Cloudinary
- Razorpay

---

# 🔐 Authentication

- JWT Authentication
- Protected Routes
- Secure Password Hashing (Bcrypt)
- Role-based Access (Admin/User)

---

# 🛒 User Workflow

1. User registers or logs in.
2. Browse available products.
3. View detailed product information.
4. Add products to cart.
5. Proceed to checkout.
6. Complete payment using Razorpay.
7. Order is stored in MongoDB.
8. User can track previous orders.

---

# 👨‍💼 Admin Workflow

- Login as Admin
- Manage Products
- Upload Product Images
- View Customer Orders
- Update Order Status

---

# 📦 API Modules

- Authentication API
- Product API
- Cart API
- Order API
- Payment API
- Upload API

---

# 📱 Responsive Design

The application is fully responsive and optimized for:

- Desktop
- Tablet
- Mobile Devices

---

# 🔧 Installation

### Clone Repository

```bash
git clone https://github.com/simrankumari-dev/ShopGenius-E-Commerce-Platform-with-AI-Inspired-Features-MERN-Stack-
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Admin

```bash
cd admin
npm install
npm run dev
```

### Backend

```bash
cd backend
npm install
npm start
```

---

# 🌐 Environment Variables

Create a `.env` file inside the backend folder.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

CLOUDINARY_NAME=your_cloudinary_name

CLOUDINARY_API_KEY=your_cloudinary_api_key

CLOUDINARY_SECRET_KEY=your_cloudinary_secret

RAZORPAY_KEY_ID=your_key

RAZORPAY_SECRET=your_secret
```

---


---

# 🔮 Future Improvements

- Wishlist
- Product Reviews
- Coupon System
- Search & Filters
- Email Notifications
- Inventory Management
- Dark Mode

---

# 👩‍💻 Author

**Simran Kumari**


- MERN Stack Developer
- Frontend Developer

---

⭐ If you like this project, don't forget to star the repository.