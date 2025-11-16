E-Commerce
A modern, responsive e-commerce web application built using React, styled with Tailwind CSS, authenticated through Firebase, and powered by product data from the Platzi Fake Store API.
The application replicates the core structure of real shopping platforms with features like browsing products, searching, filtering, adding to cart, and completing a mock checkout.


# Live Demo
  Link: https://imaginative-donut-6edab4.netlify.app



# Tech Stack
Frontend
React (Create React App)
React Router
Context API

Styling
Tailwind CSS

Authentication
Firebase Authentication (Google Login)

API
Platzi Fake Store API
https://api.escuelajs.co/api/v1/

Deployment
Netlify  


# Environment Variables
 Create a .env file in the root of the project and add:
REACT_APP_FIREBASE_API_KEY=your_key_here
REACT_APP_FIREBASE_AUTH_DOMAIN=your_domain
REACT_APP_FIREBASE_PROJECT_ID=your_project_id
REACT_APP_FIREBASE_STORAGE_BUCKET=your_bucket
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
REACT_APP_FIREBASE_APP_ID=your_app_id
REACT_APP_FIREBASE_MEASUREMENT_ID=your_measurement_id

REACT_APP_API=your_custom_api_key

# Features
Product Browsing:
Product list fetched dynamically from FakeAPI
Individual product detail pages
Image gallery + full description
Price & category display

Search & Filter:
Search by product name
Filter products by categories
Improved product navigation experience

Shopping Cart:
Add / Remove items
Quantity management
Real-time total price calculation
Cart stored in Context API

Mock Checkout:
Simulated checkout flow
Order saved in localStorage
Separate “My Orders” section for viewing placed orders

User Authentication:
Login with Google (Firebase Authentication)
Shows user photo & name after login
Logout functionality included

User Interface:
Fully responsive
Tailwind-based custom design



# How to Run Locally
1. Clone the repository:
git clone https://github.com/YOUR-USERNAME/ecommerce-clone.git
cd ecommerce-clone

2. Install dependencies
npm install

3. Add your .env file
4. Start the development server
npm start


The app will open at:
👉 http://localhost:3000




