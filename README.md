# Employee Management System - Attendance & Leave Management

A modern, responsive web application for employee attendance tracking and leave management built with **HTML5**, **CSS3**, and **Vanilla JavaScript**. Fully responsive design with Flexbox and CSS Grid layouts.

## 🎯 Features

### 1. **Authentication (Login Page)**
- Simple and clean login form
- Employee ID and Password authentication
- Demo credentials: `EMP001` / `demo123`
- Remember me functionality
- Mock Firebase authentication setup
- Session persistence with localStorage

### 2. **Dashboard**
- Real-time attendance summary
- Quick stats cards showing:
  - Check-in/Check-out times
  - Break duration
  - Working hours
  - Overtime calculation
  - Leave balance
- Monthly statistics:
  - Total days worked
  - Leaves taken
  - Average working hours
  - Attendance percentage
- Responsive grid layout

### 3. **Attendance Tracking**
- **Check-In/Check-Out**: One-click button to mark presence
- **Break Management**: Start and end break tracking
- **Break Duration**: Automatic calculation of break time
- **Attendance Records Table**: 
  - View historical records
  - Filter by month
  - See check-in/out times, breaks, and working hours
- **Status Display**: Real-time status indicator

### 4. **Leave Management**
- **Leave Request Form**:
  - Multiple leave types (Sick, Casual, Earned, Maternity, Unpaid)
  - Date range selection
  - Automatic day calculation
  - Leave balance checking
  - Reason input
- **Leave History Table**:
  - View all leave requests
  - Filter by status (Pending, Approved, Rejected)
  - See applied dates and leave types
- **Leave Balance Summary**:
  - Visual cards showing available leave for each type
  - Total leave balance
- **Status Tracking**: Pending, Approved, Rejected statuses

## 🎨 Design & Responsive Features

### Responsive Design Breakpoints
- **Desktop**: 1024px+ (Full layout with sidebar)
- **Tablet**: 768px - 1023px (Flexible grid, optimized spacing)
- **Mobile**: 480px - 767px (Single column, touch-friendly)
- **Small Mobile**: < 480px (Compact layout)

### CSS3 Features Used
- **CSS Grid**: Overall layout structure (`grid-template-columns`)
- **Flexbox**: Cards, buttons, and component alignment
- **Media Queries**: Responsive design for all screen sizes
- **CSS Variables**: Consistent theming and spacing
- **Gradients**: Modern visual design with linear gradients
- **Transitions & Animations**: Smooth interactions
- **Box Shadows**: Depth and hierarchy
- **Border Radius**: Modern rounded corners

### Color Scheme
- **Primary**: `#3b82f6` (Blue)
- **Success**: `#10b981` (Green)
- **Danger**: `#ef4444` (Red)
- **Warning**: `#f59e0b` (Amber)
- **Info**: `#06b6d4` (Cyan)
- **Background**: `#f3f4f6` (Light Gray)
- **Text**: `#1f2937` (Dark Gray)

## 📁 Project Structure

```
task 2/
├── index.html                 # Login page
├── dashboard.html             # Dashboard page
├── attendance.html            # Attendance tracking page
├── leave.html                 # Leave management page
├── assets/
│   ├── css/
│   │   ├── styles.css         # Global styles (19KB)
│   │   ├── login.css          # Login page specific styles
│   │   ├── dashboard.css      # Dashboard page specific styles
│   │   ├── attendance.css     # Attendance page specific styles
│   │   └── leave.css          # Leave page specific styles
│   ├── js/
│   │   ├── firebase-config.js # Firebase config & utilities
│   │   ├── login.js           # Login functionality
│   │   ├── dashboard.js       # Dashboard functionality
│   │   ├── attendance.js      # Attendance tracking logic
│   │   └── leave.js           # Leave management logic
│   └── img/
│       └── avatar.svg         # User avatar
└── README.md                  # Project documentation
```

## 🚀 Quick Start

### 1. Open in Browser
Simply open `index.html` in your web browser. No server setup required!

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

### 2. Demo Login
Use these credentials to test the application:
- **Employee ID**: `EMP001`
- **Password**: `demo123`

### 3. Navigation
- After login, use the left sidebar to navigate between pages
- Click logout to return to login page

## 💾 Data Storage

The application uses **localStorage** for data persistence:
- `employeeId`: Currently logged-in employee ID
- `employeeName`: Employee name for display
- `attendanceRecords`: Array of attendance records
- `leaveRecords`: Array of leave requests
- `leaveBalance`: Object with leave balance for each type

**Note**: Data is stored locally in the browser and will persist across sessions.

## 🔧 Firebase Integration

The application is structured to work with Firebase:

### Setup Firebase (Optional)
1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Get your Firebase config
3. Update `assets/js/firebase-config.js`:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_AUTH_DOMAIN",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_STORAGE_BUCKET",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

4. Uncomment Firebase methods in `login.js`, `dashboard.js`, etc.

## 📱 Responsive Design Details

### Mobile-First Approach
- **Flexbox layout** for flexible component arrangement
- **CSS Grid** for main layout structure
- **Media queries** for breakpoint-specific styles
- **Touch-friendly buttons** with adequate padding
- **Readable font sizes** on all screen sizes

### Key Responsive Features
- Sidebar collapses on mobile (can be toggled)
- Cards stack vertically on small screens
- Tables become scrollable on mobile
- Forms use single-column layout on mobile
- Buttons are full-width on mobile for easy interaction

### Example: Stats Grid
```css
/* Desktop: 3 columns */
@media (min-width: 1024px) {
    .stats-grid { grid-template-columns: repeat(3, 1fr); }
}

/* Tablet: 2 columns */
@media (max-width: 768px) {
    .stats-grid { grid-template-columns: repeat(2, 1fr); }
}

/* Mobile: 1 column */
@media (max-width: 480px) {
    .stats-grid { grid-template-columns: 1fr; }
}
```

## 🎯 Available Employee IDs (Demo)

| Employee ID | Name | Password |
|-------------|------|----------|
| EMP001 | John Doe | demo123 |
| EMP002 | Jane Smith | demo123 |

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Styling**: CSS3 (Flexbox, Grid, Media Queries)
- **Storage**: localStorage (browser storage)
- **Authentication**: Mock (can be replaced with Firebase)
- **No Dependencies**: Pure vanilla implementation, no frameworks or libraries

## 📊 Key Calculations

### Working Hours
- Calculated from check-in and check-out times
- Breaks are automatically deducted
- Format: `HH:MM`

### Leave Days
- Calculated from start and end dates
- Includes weekends (can be modified)
- Automatic balance deduction

### Overtime
- Hours worked beyond 8 hours per day
- Calculated monthly
- Accumulated for the entire month

### Attendance Percentage
- Days worked / Total working days * 100
- Based on 22 working days per month

## 🎨 Customization

### Change Theme Colors
Edit CSS variables in `assets/css/styles.css`:

```css
:root {
    --color-primary: #3b82f6;      /* Change primary color */
    --color-success: #10b981;      /* Change success color */
    --color-danger: #ef4444;       /* Change danger color */
    /* ... more colors ... */
}
```

### Modify Leave Types
Edit `MOCK_DATA` in `assets/js/firebase-config.js`:

```javascript
MOCK_DATA.leaveTypes = {
    sick: { name: 'Sick Leave', balance: 10 },
    casual: { name: 'Casual Leave', balance: 12 },
    // Add more types...
};
```

### Add More Employees
Edit `MOCK_DATA.employees` in `assets/js/firebase-config.js`:

```javascript
MOCK_DATA.employees = {
    'EMP001': { name: 'John Doe', password: 'demo123', email: 'john@example.com' },
    'EMP003': { name: 'New Employee', password: 'password', email: 'new@example.com' },
};
```

## 🐛 Debugging

### Check Browser Console
- Open Developer Tools (F12)
- Go to Console tab
- Check for any errors
- View localStorage: `localStorage` in console

### View Stored Data
```javascript
// In browser console
localStorage.getItem('attendanceRecords')
localStorage.getItem('leaveRecords')
localStorage.getItem('leaveBalance')
```

### Clear Data
```javascript
// In browser console
localStorage.clear()
```

## 📝 Future Enhancements

- [ ] Backend API integration
- [ ] Real Firebase authentication
- [ ] PDF export for attendance/leave reports
- [ ] Email notifications
- [ ] Admin dashboard for approving leaves
- [ ] Biometric check-in support
- [ ] Real-time notifications
- [ ] Dark mode theme
- [ ] Attendance analytics & charts
- [ ] Mobile app (React Native/Flutter)

## 📄 Browser Support

- ✅ Chrome/Chromium (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🔒 Security Notes

**This is a demo application.** For production use:
- Never store passwords in localStorage
- Use secure HTTPS connections
- Implement proper backend authentication
- Add CSRF protection
- Validate data on backend
- Use environment variables for sensitive data

## 📞 Support & Contact

For issues or questions, please create an issue or contact the development team.

---

**Version**: 1.0  
**Last Updated**: June 2026  
**Built with**: HTML5, CSS3, JavaScript  
**License**: MIT
#   a t t e n d a n c e -  
 