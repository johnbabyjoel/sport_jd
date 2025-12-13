# JD Sports - Simple MERN E-commerce Application

A beginner-friendly MERN stack e-commerce application for sports items with basic CRUD operations.

## Features

- Product listing by categories (Men, Women, Kids)
- Admin panel to add/delete products
- Image upload functionality
- Simple and clean UI
- MongoDB database storage

## Project Structure

```
jdsports/
├── backend/
│   ├── models/
│   │   └── Product.js          # Product schema
│   ├── routes/
│   │   └── productRoutes.js    # API routes
│   ├── uploads/                # Uploaded images folder
│   ├── .env                    # Environment variables
│   ├── server.js               # Express server
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   └── ProductCard.js  # Product display component
│   │   ├── pages/
│   │   │   ├── Home.js         # All products page
│   │   │   ├── Men.js          # Men's products
│   │   │   ├── Women.js        # Women's products
│   │   │   ├── Kids.js         # Kids' products
│   │   │   └── Admin.js        # Admin panel
│   │   ├── App.js              # Main app component
│   │   ├── App.css             # Styles
│   │   ├── index.js            # Entry point
│   │   └── index.css
│   └── package.json
│
└── README.md
```

## Prerequisites

Before running this project, make sure you have installed:

1. **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
2. **MongoDB** - [Download here](https://www.mongodb.com/try/download/community)

## Installation & Setup

### Step 1: Install MongoDB

1. Download and install MongoDB Community Edition
2. Start MongoDB service:
   - **Windows**: MongoDB should start automatically after installation
   - **Mac/Linux**: Run `mongod` in terminal

### Step 2: Setup Backend

1. Open terminal and navigate to backend folder:
   ```bash
   cd backend
   ```

2. Install backend dependencies (Express, Mongoose, etc.):
   ```bash
   npm install
   ```
   **Note:** This installs packages only for the backend!

3. Make sure `.env` file exists with:
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/jdsports
   ```

4. Start the backend server:
   ```bash
   npm start
   ```

   You should see:
   ```
   🚀 Server is running on port 5000
   ✅ Connected to MongoDB
   ```

### Step 3: Setup Frontend

1. Open a **NEW terminal window** (keep backend running!)
2. Navigate to frontend folder:
   ```bash
   cd frontend
   ```

3. Install frontend dependencies (React, Axios, etc.):
   ```bash
   npm install
   ```
   **Note:** This installs packages only for the frontend!

4. Start the React app:
   ```bash
   npm start
   ```

   The browser should automatically open at `http://localhost:3000`

## How to Use

### Adding Products (Admin Panel)

1. Click on **Admin** in the navigation bar
2. Fill in the product form:
   - **Product Name**: Enter the name (e.g., "Nike Running Shoes")
   - **Image**: Click "Choose File" and select an image
   - **Price**: Enter the price (e.g., 99.99)
   - **Stock Quantity**: Enter available stock (e.g., 50)
   - **Category**: Select Men, Women, or Kids
3. Click **Add Product** button
4. The product will appear in the table below and on the respective category page

### Viewing Products

- Click **Home** to see all products
- Click **Men** to see men's sports items
- Click **Women** to see women's sports items
- Click **Kids** to see kids' sports items

### Deleting Products

1. Go to **Admin** panel
2. In the products table, click **Delete** button next to any product
3. Confirm deletion

## API Endpoints

### Products

- `GET /api/products` - Get all products
- `GET /api/products/category/:category` - Get products by category (Men/Women/Kids)
- `GET /api/products/:id` - Get single product by ID
- `POST /api/products` - Create new product (with image upload)
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

## Technologies Used

### Backend
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - MongoDB object modeling
- **Multer** - File upload handling
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variables

### Frontend
- **React** - UI library
- **React Router** - Navigation
- **Axios** - HTTP requests
- **CSS** - Styling

## Common Issues & Solutions

### Issue 1: MongoDB Connection Error
**Error**: `MongooseServerSelectionError: connect ECONNREFUSED`

**Solution**: Make sure MongoDB is running:
- Windows: Check Services and start MongoDB
- Mac/Linux: Run `mongod` in terminal

### Issue 2: Port Already in Use
**Error**: `Port 5000 is already in use`

**Solution**:
- Kill the process using port 5000, or
- Change PORT in `.env` file to different number (e.g., 5001)

### Issue 3: CORS Error
**Error**: `Access-Control-Allow-Origin error`

**Solution**: Make sure backend server is running and CORS is enabled in `server.js`

### Issue 4: Images Not Displaying
**Solution**:
- Check that `uploads` folder exists in backend
- Verify backend server is running
- Check that image path in database starts with `/uploads/`

## Testing the Application

1. Start both backend and frontend servers
2. Open browser at `http://localhost:3000`
3. Go to Admin panel
4. Add a few products with different categories
5. Navigate to Men/Women/Kids pages to verify products appear correctly
6. Test delete functionality from Admin panel

## Notes for Students

- This is a **basic implementation** for learning purposes
- No authentication is implemented (not required for assignment)
- Images are stored locally in the `uploads` folder
- Database credentials are not secured (only for development)
- No form validation on frontend (basic validation on backend)
- Styling is minimal but functional

## Future Enhancements (Optional)

If you want to improve this project:
- Add product update/edit functionality
- Add search functionality
- Add shopping cart
- Add user authentication
- Deploy to Heroku/Vercel
- Add form validation
- Add loading spinners
- Add error handling UI

## Need Help?

Common commands:

```bash
# IMPORTANT: Install dependencies separately for backend and frontend!

# Backend installation & start
cd backend
npm install        # Install backend packages
npm start          # Start backend server

# Frontend installation & start (in NEW terminal)
cd frontend
npm install        # Install frontend packages
npm start          # Start React app

# Check MongoDB status (Mac/Linux)
mongod --version

# View all running processes on port 5000
# Windows
netstat -ano | findstr :5000

# Mac/Linux
lsof -i :5000
```

---

**Good luck with your assignment!** 
"# JDSports" 
"# JDSports" 
