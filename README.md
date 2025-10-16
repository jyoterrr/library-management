# 📚 Library Management System

A full-stack MERN (MongoDB, Express.js, React, Node.js) application for managing a library system with user authentication, book borrowing, and admin functionality.

## ✨ Features

### 👥 User Features
- **User Registration & Login** - Secure JWT-based authentication
- **Browse Books** - Search and filter books by category, title, or author
- **Borrow Books** - Borrow available books with automatic due date calculation
- **Return Books** - Return borrowed books with fine calculation for overdue items
- **View Borrowed Books** - Track current and past borrowed books
- **Fine Management** - Automatic fine calculation (₹10 per day for overdue books)

### 🧑‍💼 Admin Features
- **Book Management** - Add, edit, and delete books
- **Inventory Control** - Manage total copies and available copies
- **User Management** - View user borrowing history
- **Category Management** - Organize books by categories

## 🛠️ Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **express-validator** - Input validation

### Frontend
- **React** - UI library
- **Vite** - Build tool
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **Bootstrap 5** - CSS framework

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd library-management
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Environment Setup**
   
   Create a `.env` file in the backend directory:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/library_management
   JWT_SECRET=your_jwt_secret_key_here
   NODE_ENV=development
   ```

5. **Start the application**

   **Backend (Terminal 1):**
   ```bash
   cd backend
   npm run dev
   ```

   **Frontend (Terminal 2):**
   ```bash
   cd frontend
   npm run dev
   ```

6. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## 📁 Project Structure

```
library-management/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── userController.js
│   │   └── bookController.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── errorMiddleware.js
│   ├── models/
│   │   ├── userModel.js
│   │   └── bookModel.js
│   ├── routes/
│   │   ├── userRoutes.js
│   │   └── bookRoutes.js
│   ├── .env
│   ├── package.json
│   └── server.js
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   ├── BookCard.jsx
    │   │   └── ProtectedRoute.jsx
    │   ├── context/
    │   │   └── AuthContext.jsx
    │   ├── pages/
    │   │   ├── Login.jsx
    │   │   ├── Register.jsx
    │   │   ├── Books.jsx
    │   │   ├── BorrowedBooks.jsx
    │   │   └── AdminPanel.jsx
    │   ├── utils/
    │   │   └── api.js
    │   ├── App.jsx
    │   ├── index.css
    │   └── main.jsx
    ├── index.html
    ├── package.json
    └── vite.config.js
```

## 🔧 API Endpoints

### Authentication
- `POST /api/users/register` - Register a new user
- `POST /api/users/login` - Login user
- `GET /api/users/profile` - Get user profile (Protected)
- `GET /api/users/borrowed` - Get user's borrowed books (Protected)
- `PUT /api/users/return/:bookId` - Return a borrowed book (Protected)

### Books
- `GET /api/books` - Get all books (with pagination, search, filter)
- `GET /api/books/:id` - Get single book
- `POST /api/books` - Create new book (Admin only)
- `PUT /api/books/:id` - Update book (Admin only)
- `DELETE /api/books/:id` - Delete book (Admin only)
- `PUT /api/books/borrow/:id` - Borrow a book (Protected)
- `GET /api/books/categories` - Get all book categories

## 🎯 Key Features Explained

### Book Borrowing Logic
- Users can borrow books if copies are available
- Due date is automatically set to 7 days from borrow date
- Fine calculation: ₹10 per day for overdue books
- Books cannot be deleted if they have borrowed copies

### User Roles
- **User**: Can browse, borrow, and return books
- **Admin**: Full access to book management and user data

### Security Features
- JWT token-based authentication
- Password hashing with bcrypt
- Protected routes for authenticated users
- Admin-only routes for sensitive operations
- Input validation and sanitization

## 🎨 UI/UX Features

- **Responsive Design** - Works on desktop, tablet, and mobile
- **Bootstrap Components** - Clean and modern interface
- **Real-time Updates** - Immediate feedback for user actions
- **Loading States** - Better user experience during API calls
- **Error Handling** - User-friendly error messages
- **Search & Filter** - Easy book discovery
- **Pagination** - Efficient handling of large book collections

## 🔮 Future Enhancements

- Email notifications for due dates
- Book reservations system
- Advanced reporting and analytics
- Book reviews and ratings
- Mobile app development
- Integration with external book APIs
- Automated fine collection
- Multi-language support

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

Created with ❤️ for learning and educational purposes.

---

**Happy Reading! 📖✨**
