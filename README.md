# 🏨 Luxury Haven Hotel - Booking System

Professional hotel booking application with user authentication and room reservations.

## 🌐 Live Website

**Book your stay at:** [https://ngys9919.github.io/luxury-haven-booking/](https://ngys9919.github.io/luxury-haven-booking/)

## ✨ Features

### User Authentication
- User registration with email and password
- Secure login system
- Session management with localStorage
- Password validation
- User profile display
- Logout functionality

### Room Browsing
Six luxury rooms available for booking with detailed information including high-quality images, prices per night, room descriptions, and amenity lists. Each room card features a prominent "Book Now" button for easy reservation.

**Available Rooms:**
1. **Deluxe Ocean View Suite** - $299.99/night
   - King-size bed, Ocean view balcony, Luxury bathroom
2. **Executive Business Room** - $189.99/night
   - Queen bed, Work desk, High-speed WiFi
3. **Family Garden Suite** - $349.99/night
   - Two queen beds, Garden view, Kitchenette
4. **Cozy Standard Room** - $129.99/night
   - Double bed, City view, Compact design
5. **Presidential Penthouse** - $799.99/night
   - Master suite, Private terrace, Butler service
6. **Mountain View Cabin** - $249.99/night
   - King bed, Fireplace, Mountain views

### Booking System
The interactive booking modal allows users to select check-in and check-out dates using date pickers, choose the number of guests with a dropdown selector, and view automatic price calculation based on the number of nights. The system displays booking summaries with total costs and provides confirmation notifications upon successful booking.

### My Bookings
Users can view all their reservations with complete booking details including room information, guest details, dates, and prices. The interface provides status indicators for confirmed bookings, search functionality to find specific reservations, and the ability to cancel bookings if needed.

### Responsive Design
The application features a mobile-first responsive layout that works seamlessly across all devices. The design includes a beautiful gradient hero section, smooth animations and transitions, modern card-based layouts, and professional color schemes with intuitive navigation.

## 🎨 Design Features

### Hero Section
- Eye-catching gradient background
- Welcome message and tagline
- Call-to-action button
- Smooth scroll animation

### Room Cards
- High-quality room images
- Price badges
- Amenity icons
- Hover effects
- Book Now buttons

### Booking Modal
- Clean, centered design
- Date picker inputs
- Guest selection dropdown
- Price calculation display
- Confirmation button

### Navigation Bar
- Logo and branding
- Navigation links
- Auth buttons (Login/Sign Up)
- User profile display
- Logout button

## 💾 Data Storage

All data is stored in browser localStorage:
- User accounts (email, password, full name)
- Authentication sessions
- Booking records
- Room information

Data persists across page refreshes but is local to each browser.

## 🚀 Technology

- **Pure HTML5** - Semantic markup
- **Vanilla CSS** - Custom responsive styling
- **Vanilla JavaScript** - No framework dependencies
- **LocalStorage API** - Client-side data persistence

## 📱 Browser Compatibility

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🔒 Security Features

- Password validation (minimum 6 characters)
- Email format validation
- Duplicate email prevention
- Session management
- Secure logout

## 🎯 User Flow

1. **Landing Page** → View hero section and room listings
2. **Sign Up** → Create account with email and password
3. **Login** → Access account with credentials
4. **Browse Rooms** → View available rooms with details
5. **Book Room** → Select dates, guests, and confirm booking
6. **My Bookings** → View and manage reservations
7. **Logout** → End session securely

## 📊 Features in Detail

### Registration
- Email and password input
- Full name collection
- Password confirmation
- Duplicate email check
- Automatic login after signup

### Login
- Email and password authentication
- Remember session
- Error handling
- Success notifications

### Room Selection
- Visual room cards
- Price display
- Amenity lists
- Quick booking access

### Booking Process
- Date validation (check-out after check-in)
- Guest count selection (1-10)
- Automatic price calculation
- Booking confirmation
- Success notification

### Booking Management
- View all bookings
- Search by room or guest
- Status display
- Booking details
- Cancel functionality

## 🎓 Use Cases

Perfect for:
- Hotel booking demonstrations
- Portfolio projects
- Learning web development
- Prototyping booking systems
- Training and education
- UI/UX showcases

## 🔧 Local Development

To run locally:
1. Download `index.html`
2. Open in any modern web browser
3. No server or build process required

## 📝 Notes

- This is a demo application using localStorage
- Data is not shared between users or devices
- For production use, connect to a real backend API
- All bookings are stored locally in the browser

## 🔗 Related Projects

- **Admin Panel:** [Luxury Haven Admin](https://ngys9919.github.io/luxury-haven-admin/)
- **Full-Stack FARM App:** [Hotel Booking FARM Stack](https://github.com/ngys9919/hotel-booking-farm-stack)
- **Test Documentation:** [Authentication Test Plan](https://ngys9919.github.io/hotel-booking-farm-stack/)

## 📄 License

MIT License - Free to use and modify

## 👤 Author

Created as part of the Luxury Haven Hotel project suite.

---

**Version:** 1.0  
**Last Updated:** February 2026  
**Status:** Production Ready
