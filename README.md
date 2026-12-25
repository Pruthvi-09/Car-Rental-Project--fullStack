# 🚗 CarRental - Modern Car Rental Platform

A full-stack car rental web application built with React, Vite, and modern web technologies. This platform provides a seamless experience for both customers to rent vehicles and owners to manage their car rental business.

![React](https://img.shields.io/badge/React-19.2.0-blue?logo=react) ![Vite](https://img.shields.io/badge/Vite-7.2.2-purple?logo=vite) ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4.18-06B6D4?logo=tailwindcss) ![Framer Motion](https://img.shields.io/badge/Framer%20Motion-12.23.24-pink?logo=framer) ![Redux](https://img.shields.io/badge/Redux-764ABC?logo=redux&logoColor=white)
## ✨ Features

### For Customers
- 🔍 **Smart Search & Filtering** - Search cars by brand, model, category, or transmission type
- 📅 **Availability Checker** - Check car availability for specific dates and locations
- 🚙 **Car Details** - View comprehensive car information with image galleries
- 📱 **Responsive Design** - Fully optimized for mobile, tablet, and desktop devices
- 📖 **Booking Management** - View and manage your bookings in one place
- 🔐 **User Authentication** - Secure login and registration system
- 💳 **Multiple Payment Options** - Support for various payment methods

### For Car Owners
- 📊 **Admin Dashboard** - Monitor business metrics including total cars, bookings, and revenue
- ➕ **Car Management** - Add, edit, and delete car listings with ease
- 📋 **Booking Management** - Track pending, confirmed, and completed bookings
- 💰 **Revenue Tracking** - View monthly revenue and financial insights
- 🎯 **Real-time Updates** - Instant updates on booking status changes
- 📈 **Analytics** - Recent booking activities and performance metrics

### Technical Highlights
- ⚡ **Lightning Fast** - Powered by Vite for ultra-fast development and production builds
- 🎨 **Smooth Animations** - Framer Motion for fluid page transitions and interactions
- 🎭 **Loading States** - Skeleton loaders and suspense boundaries for better UX
- 🔄 **Lazy Loading** - Code splitting and lazy component loading for optimal performance
- 🌐 **API Integration** - RESTful API communication with Axios
- 🎯 **Context Management** - Centralized state management with React Context
- 🔔 **Toast Notifications** - User-friendly feedback with react-hot-toast
- 🎨 **Modern UI** - Clean and intuitive interface built with TailwindCSS

## 🚀 Live Demo

**Website Screenshots:**

1. **Homepage Hero** - Showcase the main hero section with search functionality
2. **Car Listings** - Display the car browsing page with filters
3. **Car Details** - Show individual car details with image gallery
4. **Booking Calendar** - Demonstrate the date picker interface
5. **Admin Dashboard** - Display owner dashboard with metrics
6. **Manage Cars** - Show car management interface
7. **Mobile View** - Screenshots of responsive mobile design

## 🛠️ Tech Stack

### Frontend
- **React 19.2.0** - Latest React with modern features
- **Vite 7.2.2** - Next-generation frontend build tool
- **React Router DOM 7.9.6** - Declarative routing for React
- **TailwindCSS 3.4.18** - Utility-first CSS framework
- **Framer Motion 12.23.24** - Production-ready animation library
- **Axios** - Promise-based HTTP client
- **React Hot Toast** - Beautiful toast notifications

### Development Tools
- **ESLint** - Code linting and quality
- **PostCSS & Autoprefixer** - CSS processing
- **Dotenv** - Environment variable management

## 📦 Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager
- Backend API server (refer to backend documentation)

### Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/carRental.git
cd carRental
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment variables**

Create a `.env` file in the root directory:

```env
VITE_BASE_URL=your_backend_api_url
VITE_CURRENCY=$
```

4. **Start development server**
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## 🔧 Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build production-ready application
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint for code quality checks

## 📱 Mobile Optimization

This application is fully optimized for mobile devices with:

- ✅ Touch-friendly interface with 44px minimum touch targets
- ✅ Responsive layouts that adapt to all screen sizes
- ✅ Mobile-first design approach
- ✅ Swipe gestures for image galleries
- ✅ Collapsible navigation menu
- ✅ Optimized images and lazy loading
- ✅ Smooth 60fps animations

For detailed mobile optimization information, see [MOBILE_OPTIMIZATION.md](./MOBILE_OPTIMIZATION.md)

## 🎨 Animation Features

The application uses Framer Motion for smooth, performant animations:

- Page transitions between routes
- Staggered animations for car listings
- Interactive button hover and tap effects
- Scroll-triggered animations
- Modal and dialog animations
- Skeleton loading states

For detailed animation documentation, see [ANIMATIONS.md](./ANIMATIONS.md)

## 🏗️ Project Structure

```
carRental/
├── public/                 # Static assets
├── src/
│   ├── assets/            # Images, icons, and SVGs
│   ├── components/        # Reusable components
│   │   ├── Banner.jsx
│   │   ├── CarCard.jsx
│   │   ├── Footer.jsx
│   │   ├── Hero.jsx
│   │   ├── Navbar.jsx
│   │   └── ...
│   ├── context/           # React Context API
│   │   └── AppContext.jsx
│   ├── pages/             # Page components
│   │   ├── Home.jsx
│   │   ├── Cars.jsx
│   │   ├── CarDetails.jsx
│   │   ├── MyBookings.jsx
│   │   └── owner/         # Owner dashboard pages
│   │       ├── Dashboard.jsx
│   │       ├── AddCar.jsx
│   │       ├── ManageCars.jsx
│   │       └── ManageBookings.jsx
│   ├── utils/             # Utility functions
│   ├── App.jsx            # Main app component
│   └── main.jsx           # Entry point
├── .env                   # Environment variables
├── package.json           # Dependencies
├── tailwind.config.js     # TailwindCSS configuration
├── vite.config.js         # Vite configuration
└── README.md              # Documentation
```

## 🎯 Key Features Explanation

### Smart Search System
The application features an intelligent search system that filters cars based on multiple criteria including brand, model, category, and transmission type in real-time.

### Availability Checking
Users can check car availability by selecting pickup/return dates and locations. The system queries the backend API to ensure accurate availability data.

### Owner Dashboard
Car owners get access to a comprehensive dashboard showing:
- Total cars in inventory
- Booking statistics (total, pending, confirmed)
- Monthly revenue tracking
- Recent booking activities
- Quick action cards

### Booking Calendar
An interactive calendar component allows users to select rental dates with visual feedback for available and unavailable dates.

## 🔐 Authentication

The application uses JWT (JSON Web Tokens) for authentication:
- Secure login and registration
- Token-based session management
- Role-based access (Customer vs Owner)
- Automatic token refresh
- Protected routes

## 🌐 API Integration

The frontend communicates with a backend API for:
- User authentication and authorization
- Car inventory management
- Booking operations
- Availability checking
- Payment processing

API endpoints are configured via environment variables for easy deployment across environments.

## 📊 Performance Optimizations

- **Code Splitting** - Routes are lazy-loaded for faster initial load
- **Image Optimization** - Lazy loading of images below the fold
- **Bundle Size** - Tree-shaking and minification in production
- **Caching** - Strategic use of React state and context
- **Suspense Boundaries** - Graceful loading states for async components

## 🎨 Design Features

- Clean, modern interface with consistent spacing
- Intuitive navigation with breadcrumbs
- Responsive grid layouts
- Card-based design system
- Consistent color palette
- High contrast for accessibility
- Smooth transitions and animations



## 🙏 Acknowledgments

- React team for the amazing framework
- Vite team for the blazing-fast build tool
- TailwindCSS for the utility-first approach
- Framer Motion for smooth animations
- All contributors and supporters

## 📧 Contact

For questions or support, please reach out:
- Email: pruthvirajsankpal2003@gmail.com

---

⭐ If you found this project helpful, please give it a star!

**Made with ❤️ and React**
