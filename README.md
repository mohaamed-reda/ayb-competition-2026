# AYB Competition 2026 Website

A modern, responsive website for the AYB (Accelerate Your Business) Competition 2026 - a talent development program connecting students with leading employers in Egypt.

![AYB Competition Logo](assets/AYB%20Competition%20logo%20with%20color%20code%20%23e1c396.png)

## 🎯 Overview

The AYB Competition is an educational-to-employment program that bridges the gap between theoretical learning and real-world market needs. This website serves as the main platform for:

- Showcasing the competition and its tracks
- Accepting applications from university students
- Managing applicants through an admin dashboard
- Providing information about the program phases

## 🚀 Features

### Public Pages
- **Homepage** - Hero section, program overview, tracks, enrollment criteria, and case study
- **About Us** - Detailed information about the program structure and phases
- **Apply** - Application form with file upload for CVs
- **Contact** - Contact form and location information
- **Login** - User and admin authentication

### Admin Dashboard
- Dashboard with statistics and analytics
- Applicant management with filters and search
- Export functionality (CSV)
- Track management
- Announcement management
- Document management
- Reviewer assignment

## 📁 Project Structure

```
web site/
├── index.html              # Homepage
├── about.html              # About page
├── apply.html              # Application form
├── contact.html            # Contact page
├── login.html              # Login page
├── admin.html              # Admin dashboard
│
├── assets/                 # Images and media
│   ├── AYB Competition logo with color code #e1c396.png
│   ├── pattern shape with color code #8d1c3d.png
│   ├── pattern shape with color code #e1c396.png
│   └── [event photos]
│
├── css/
│   ├── style.css           # Main stylesheet
│   ├── animations.css      # Animation styles
│   └── admin.css           # Admin dashboard styles
│
├── js/
│   ├── main.js             # Core JavaScript
│   ├── apply.js            # Application form logic
│   ├── contact.js          # Contact form logic
│   ├── login.js            # Login functionality
│   └── admin.js            # Admin dashboard logic
│
└── backend/
    ├── server.js           # Express server
    ├── package.json        # Dependencies
    ├── .env.example        # Environment variables template
    │
    ├── config/
    │   └── database.js     # SQLite database config
    │
    ├── middleware/
    │   └── auth.js         # JWT authentication
    │
    ├── routes/
    │   ├── auth.js         # Authentication routes
    │   ├── applicants.js   # Applicant CRUD
    │   ├── tracks.js       # Track management
    │   ├── announcements.js # Announcement management
    │   └── upload.js       # File upload handling
    │
    └── scripts/
        └── init-db.js      # Database initialization
```

## 🎨 Brand Guidelines

### Colors
| Name | Hex Code | Usage |
|------|----------|-------|
| Burgundy | `#8D1C3D` | Primary color, headers |
| Pink | `#E4285F` | Accent, CTAs |
| Gold | `#E1C396` | Secondary accent |
| Dark Gray | `#404040` | Body text |
| Teal | `#008D70` | Success states |

### Typography
- **Headers**: Hagrid (fallback: Georgia)
- **Subheaders**: Montserrat Bold
- **Section Titles**: Montserrat Medium
- **Body Text**: Montserrat Regular

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3 (Custom Properties, Flexbox, Grid)
- Vanilla JavaScript (ES6+)
- Responsive Design

### Backend
- Node.js
- Express.js
- SQLite3
- JWT Authentication
- Multer (File uploads)
- bcryptjs (Password hashing)

## 📦 Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Frontend Setup
1. Clone the repository
2. Open the `web site` folder in VS Code
3. Use Live Server extension or any local server to serve the files

### Backend Setup

1. Navigate to the backend directory:
```bash
cd "web site/backend"
```

2. Install dependencies:
```bash
npm install
```

3. Create environment file:
```bash
cp .env.example .env
```

4. Edit `.env` with your settings:
```env
PORT=3000
JWT_SECRET=your_secret_key_here
ADMIN_EMAIL=admin@ayb.com
ADMIN_PASSWORD=admin123
```

5. Initialize the database:
```bash
npm run init-db
```

6. Start the server:
```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/password` - Change password

### Applicants
- `GET /api/applicants` - List applicants (Admin)
- `GET /api/applicants/stats` - Get statistics (Admin)
- `GET /api/applicants/:id` - Get applicant details
- `POST /api/applicants` - Submit application (Public)
- `PUT /api/applicants/:id` - Update applicant (Admin)
- `DELETE /api/applicants/:id` - Delete applicant (Admin)
- `POST /api/applicants/:id/status` - Update status (Admin)
- `GET /api/applicants/export/csv` - Export to CSV (Admin)

### Tracks
- `GET /api/tracks` - List all tracks (Public)
- `GET /api/tracks/:id` - Get track details
- `POST /api/tracks` - Create track (Admin)
- `PUT /api/tracks/:id` - Update track (Admin)
- `DELETE /api/tracks/:id` - Delete track (Admin)

### Announcements
- `GET /api/announcements` - List announcements (Public)
- `POST /api/announcements` - Create announcement (Admin)
- `PUT /api/announcements/:id` - Update announcement (Admin)
- `DELETE /api/announcements/:id` - Delete announcement (Admin)

### File Upload
- `POST /api/upload/cv` - Upload CV (Public)
- `POST /api/upload/document` - Upload document (Admin)

## 🔒 Default Credentials

**Admin Account:**
- Email: `admin@ayb.com`
- Password: `admin123`

**Demo User Account:**
- Email: `user@ayb.com`
- Password: `user123`

⚠️ **Important**: Change these credentials in production!

## 📱 Responsive Breakpoints

- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 🚀 Deployment

### Frontend
Deploy static files to any web hosting service:
- Netlify
- Vercel
- GitHub Pages
- Traditional hosting

### Backend
Deploy to Node.js compatible hosting:
- Heroku
- Railway
- DigitalOcean
- AWS EC2

### Environment Variables (Production)
```env
NODE_ENV=production
PORT=3000
JWT_SECRET=<strong_random_secret>
ALLOWED_ORIGINS=https://yourdomain.com
```

## 📊 Program Tracks

1. **HR Track** - Human Resources
2. **Talent Acquisition Track** - Recruitment
3. **Backend Track** - Server Development
4. **.NET Backend Track** - Microsoft Stack
5. **Digital Marketing Track** - Marketing
6. **Media Buying Track** - Advertising
7. **Network Security** - Cybersecurity
8. **Data Analysis** - Analytics
9. **Retail Banking** - Banking

## 📈 2024 Case Study Statistics

- **200+** Students reached from 25+ universities
- **6** Months of engagement
- **17** Hiring partners
- **100%** Employer NPS
- **87%** Conversion rate for 2nd round

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is proprietary and confidential. All rights reserved by AYB.

## 📞 Contact

- **Location**: Cairo, Egypt
- **Website**: [AYB Competition](https://aybcompetition.com)
- **Email**: info@aybcompetition.com

---

**AYB Competition 2026** - *Accelerate Your Business*

*Turning Every Young Talent into an Asset*
