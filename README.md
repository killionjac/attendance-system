# Online Attendance System

A comprehensive web-based attendance management system designed for educational institutions, allowing HODs (Heads of Departments) to manage students, courses, timetables, and attendance tracking with ease.

## Features

### For HODs (Head of Department)
- 🔐 Secure login & authentication
- 👥 Add and manage students
- 📚 Create and manage courses, modules, units, and sessions
- 📅 Create flexible timetables
- 🔗 Generate attendance links for scheduled classes
- 📧 Send attendance links to students
- 📊 View comprehensive attendance data
- 🔍 Filter by course, session, week, module, or unit
- 🖨️ Print attendance reports with custom filters

### For Students
- 🔐 Secure login & authentication
- 📲 Receive attendance links via notification
- ✍️ Sign and submit attendance in real-time
- 📱 Fully responsive mobile-friendly interface

### For Super Admin
- 👨‍💼 Add and manage HODs
- 🛡️ System administration

## Tech Stack

**Frontend:**
- HTML5
- CSS3 (with responsive design)
- JavaScript (ES6+)
- Animations & modern UI/UX

**Backend:**
- Python (Flask/Django)
- RESTful API

**Database:**
- MySQL

## Project Structure

```
attendance-system/
├── frontend/
│   ├── css/
│   │   ├── styles.css
│   │   ├── responsive.css
│   │   └── animations.css
│   ├── js/
│   │   ├── main.js
│   │   ├── api.js
│   │   ├── hod-dashboard.js
│   │   ├── student-portal.js
│   │   └── admin-panel.js
│   ├── pages/
│   │   ├── index.html
│   │   ├── hod-login.html
│   │   ├── hod-dashboard.html
│   │   ├── student-login.html
│   │   ├── student-portal.html
│   │   └── admin-panel.html
│   └── assets/
│       └── images/
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── requirements.txt
│   ├── models/
│   │   ├── user.py
│   │   ├── student.py
│   │   ├── course.py
│   │   ├── attendance.py
│   │   └── timetable.py
│   ├── routes/
│   │   ├── auth.py
│   │   ├── hod.py
│   │   ├── student.py
│   │   ├── admin.py
│   │   └── attendance.py
│   ├── utils/
│   │   ├── database.py
│   │   ├── email.py
│   │   └── validators.py
│   └── migrations/
├── database/
│   ├── schema.sql
│   └── sample_data.sql
├── docs/
│   ├── API.md
│   ├── DATABASE.md
│   └── INSTALLATION.md
└── .gitignore
```

## Installation

See [INSTALLATION.md](docs/INSTALLATION.md) for detailed setup instructions.

## Usage

### For HODs
1. Login with credentials provided by Super Admin
2. Navigate to dashboard
3. Add students and courses
4. Create timetable
5. Generate attendance links
6. View and filter attendance data

### For Students
1. Login with student credentials
2. View scheduled classes
3. Click attendance link when available
4. Sign and submit attendance

## Database Schema

See [DATABASE.md](docs/DATABASE.md) for complete schema documentation.

## API Documentation

See [API.md](docs/API.md) for complete API reference.

## Security Features

- Password hashing and salting
- Session management
- CSRF protection
- SQL injection prevention
- Input validation and sanitization
- Role-based access control

## Color Scheme (Student-Friendly)

- **Primary:** Vibrant Blue (#007BFF)
- **Secondary:** Soft Green (#28A745)
- **Accent:** Warm Orange (#FFC107)
- **Background:** Light Gray (#F8F9FA)
- **Text:** Dark Gray (#333333)

## Fonts

- **Headings:** Poppins (Bold, 600-700 weight)
- **Body:** Open Sans (Regular, 400 weight)
- **UI Elements:** Nunito (Medium, 500 weight)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email support@attendance-system.local or open an issue on GitHub.

---

**Version:** 1.0.0  
**Last Updated:** June 2026
