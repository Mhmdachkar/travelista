# 🛫 TRAVELISTA - Complete Travel Agency Platform

**A modern, full-stack travel agency web application built with React, Node.js, and MySQL. Discover, book, and manage your perfect travel experience with comprehensive travel services.**

## ✨ Key Features

### 🎯 **Core Travel Services**
- **Flight Booking** - Search and book flights with real-time pricing
- **Hotel Reservations** - Find and book accommodations worldwide
- **Car Rentals** - Browse and rent vehicles for your destination
- **Travel Packages** - Curated vacation packages with all-inclusive deals
- **Taxi Services** - Local transportation booking
- **Restaurant Discovery** - Find dining options at your destination
- **Attractions Guide** - Explore local attractions and activities

### 👥 **User Management**
- **Authentication System** - Secure login/signup with email verification
- **Google OAuth Integration** - Quick social login
- **User Profiles** - Manage personal information and preferences
- **Password Recovery** - Secure password reset functionality
- **Admin Dashboard** - Complete admin panel for content management

### 📱 **Interactive Features**
- **Travel Gallery** - Upload and share travel photos with social features
- **Travelmate Finder** - Connect with fellow travelers
- **Job Board** - Apply for travel agency positions
- **Contact System** - Direct communication with travel agents
- **Notifications** - Real-time updates and alerts
- **Shopping Integration** - Travel gear and accessories

### 🎨 **Modern UI/UX**
- **Responsive Design** - Mobile-first approach with Tailwind CSS
- **Smooth Animations** - Framer Motion powered interactions
- **Dark/Light Mode** - Theme switching capability
- **Component Library** - Built with shadcn/ui components
- **Accessibility** - WCAG compliant design

## 🛠️ **Technology Stack**

### Frontend
- **React 18** with TypeScript
- **Vite** for fast development and building
- **Tailwind CSS** for styling
- **Framer Motion** for animations
- **React Router** for navigation
- **TanStack Query** for data fetching
- **Firebase** for authentication

### Backend
- **Node.js** with Express.js
- **MySQL** database with connection pooling
- **JWT** authentication
- **Multer** for file uploads
- **Nodemailer** for email services
- **CORS** enabled for cross-origin requests

### Database
- **User Management** - Users, profiles, authentication
- **Travel Services** - Flights, hotels, cars, packages
- **Content Management** - Gallery, jobs, contact messages
- **Social Features** - Comments, likes, replies
- **Admin Features** - Notifications, replies, analytics

## 🚀 **Getting Started**

### Prerequisites
- Node.js (v14+)
- MySQL (v5.7+)
- XAMPP (for local development)

### Installation
```bash
# Clone the repository
git clone [your-repo-url]
cd TRAVELISTA

# Install frontend dependencies
npm install --legacy-peer-deps

# Install backend dependencies
cd backend
npm install

# Set up environment variables
cp dot.env .env
# Configure your database and Firebase settings

# Start the application
npm run dev  # Frontend (port 8080)
npm start    # Backend (port 5000)
```

## 📁 **Project Structure**
```
TRAVELISTA/
├── src/                    # React frontend
│   ├── components/         # Reusable UI components
│   ├── pages/             # Page components
│   ├── contexts/          # React contexts
│   ├── services/          # API services
│   └── lib/               # Utilities
├── backend/               # Node.js backend
│   ├── src/               # Server source code
│   ├── routes/            # API routes
│   ├── models/            # Database models
│   └── migrations/        # Database migrations
└── assets/                # Static assets
```

## 🌟 **Special Features**
- **Real-time Flight Search** - Integration with flight APIs
- **Weather Integration** - Destination weather information
- **Social Sharing** - Share travel experiences
- **Multi-language Support** - Internationalization ready
- **SEO Optimized** - Meta tags and structured data
- **Progressive Web App** - PWA capabilities

## 📊 **Admin Features**
- **Content Management** - Manage travel packages, destinations
- **User Management** - View and manage user accounts
- **Analytics Dashboard** - Track bookings and user engagement
- **Message Center** - Handle customer inquiries
- **Job Management** - Post and manage job openings

## 🔧 **Development**
- **Hot Reload** - Instant development feedback
- **TypeScript** - Type-safe development
- **ESLint** - Code quality enforcement
- **Component Testing** - Comprehensive test coverage
- **API Documentation** - Well-documented endpoints

## 📱 **Mobile Responsive**
- Optimized for all device sizes
- Touch-friendly interface
- Mobile-first design approach
- Progressive Web App features

## 🎯 **Perfect For**
- Travel agencies looking for a complete booking platform
- Developers learning full-stack development
- Entrepreneurs starting a travel business
- Educational projects and portfolios

## 📄 **License**
This project is open source and available under the MIT License.

---

**Ready to explore the world? Start your journey with TRAVELISTA! 🌍✈️**