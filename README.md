# 📚 BookNest – Smart Library Management & Seat Booking System

**A Web-Based Library Management, Seat Reservation and Student Activity Tracking Platform**

BookNest is a web-based library management platform designed to make library operations smarter, simpler and more efficient. It provides students with an easy way to explore books, check seat availability, reserve library seats, and monitor their study activities.

The platform includes a dedicated staff administration panel for managing books, library seats, members, Wi-Fi credentials and library analytics.

Built using modern web technologies, BookNest combines a static frontend with a cloud-based database to provide an accessible and cost-effective library management solution.

---

## 🚀 Key Features

### 👨‍🎓 Student / Member Features
- **Member Registration & Login:** Secure account creation using name, student ID and password.
- **Book Browsing:** Explore the available library book collection.
- **Live Seat Availability:** View occupied and vacant seats.
- **Seat Booking:** Reserve an available seat for 15 minutes.
- **QR Code Verification:** Confirm seat occupancy by scanning the seat's QR code.
- **Personal Dashboard:** View current bookings, visits and study activity.
- **Wi-Fi Access:** View library Wi-Fi credentials after successfully booking a seat.
- **Booking History:** Track previous seat reservations.
- **Study Analytics:** View weekly activity, total study time and favourite seats.

### 🛠️ Staff / Admin Features
- **Secure Staff Login:** Password-protected administration access.
- **Book Management:** Manage the library book collection.
- **Seat Management:** Manage library seating and availability.
- **Member Management:** Search members, reset passwords and deactivate accounts.
- **Library Analytics:** Monitor bookings, occupancy, busiest hours and member activity.
- **Wi-Fi Management:** Update the library network name and password.
- **Attendance Monitoring:** Track library visits and seat activity.

### 🌐 General Features
- Responsive and user-friendly interface.
- Dark Mode and Light Mode.
- Public access to book listings, seats and notices.
- Lost and found reporting.
- Automatic release of seats after 12 hours of continuous occupancy.
- Cloud database integration using Supabase.

---

## 💻 Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Supabase | Cloud database and backend services |
| PostgreSQL | Database management |
| SQL | Database setup and operations |
| GitHub | Version control and source code hosting |
| GitHub Pages | Website deployment |
| QR Codes | Seat verification |

---

## 🏗️ System Architecture

BookNest follows a client-server architecture.

1. **Frontend:** HTML, CSS and JavaScript provide the user interface.
2. **Backend Services:** Supabase handles authentication-related operations and database interactions through configured database functions and policies.
3. **Database:** PostgreSQL stores member accounts, books, seats, reservations and activity records.
4. **Hosting:** GitHub Pages hosts the static website.
5. **Verification:** QR codes help members confirm their physical presence at reserved seats.

---

## ⚙️ Installation & Setup

### Prerequisites
- A GitHub account.
- A Supabase account.
- Basic knowledge of HTML, CSS and JavaScript.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/BookNest.git
```

```bash
cd BookNest
```

### Step 2: Configure Supabase

1. Create a new project on [Supabase](https://supabase.com/).
2. Open the SQL Editor.
3. Open the project's `setup.sql` file.
4. Configure the staff password as instructed in the SQL file.
5. Execute the SQL script.

### Step 3: Configure API Credentials

Open `config.js` and add your Supabase Project URL and publishable (anon) key.

```javascript
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_PUBLISHABLE_KEY";
```

Use the configuration format supplied with the project if its variable names differ.

**Important:** Never expose your Supabase service role key or other secret credentials in frontend files.

### Step 4: Run the Website

Open `index.html` in your browser or use a local development server.

### Step 5: Deploy on GitHub Pages

1. Upload the project files to a GitHub repository.
2. Open Repository Settings.
3. Navigate to Pages.
4. Select **Deploy from a branch**.
5. Choose the `main` branch and `/root` folder.
6. Save the settings.

Your website will be available through the GitHub Pages URL.

---

## 📂 Project Structure

```text
BookNest/
│
├── index.html          # Main website
├── style.css           # Website styling
├── script.js           # Main application logic
├── config.js           # Supabase configuration
├── theme.js            # Dark and light mode
├── member.js           # Member functionality
├── admin.js            # Staff administration
├── setup.sql           # Database setup
│
└── README.md           # Project documentation
```

*Note: The exact filenames may vary depending on the project version.*

---

## 🔐 Security & Privacy

- Member passwords are stored using bcrypt hashing.
- Staff access is protected through password authentication.
- Database access is controlled through configured Supabase security policies.
- The public frontend uses only the Supabase publishable key.
- Wi-Fi credentials are restricted to eligible members holding a seat reservation.
- Staff can reset member passwords but cannot view existing passwords.

**Security note:** Actual protection depends on correctly configured database permissions, Row Level Security (RLS), and secure database functions. Frontend restrictions alone are not sufficient.

---

## 🎯 Project Objectives

1. Digitize traditional library seat reservation procedures.
2. Reduce manual work involved in library management.
3. Provide real-time visibility of seat availability.
4. Improve student convenience and library accessibility.
5. Maintain organized records of library visits and activities.
6. Provide staff with useful analytics for better management.

---

## 🔮 Future Scope

The project can be extended with the following features:

- AI-powered book recommendations.
- Online book issuing and returning.
- Barcode-based book tracking.
- Advanced attendance management.
- Email and notification integration.
- Fine calculation and overdue reminders.
- Mobile application integration.
- Advanced library usage reports.

---

## 🌍 Deployment

**Hosting:** GitHub Pages  
**Database:** Supabase  
**Project Type:** Full-Stack Web Application (Static Frontend + Backend as a Service)

**Live Website:** [Add Your BookNest Website URL]

**GitHub Repository:** [Add Your Repository URL]

---

## 👨‍💻 Academic Project

**Project Name:** BookNest – Smart Library Management & Seat Booking System

**Project Category:** Web Development / Database Management System

**Developed By:** [Your Name]

**Course:** Bachelor of Technology (B.Tech)

**Branch:** Computer Science and Engineering – AI & ML

**Academic Year:** 2026–2027

**College:** [Your College Name]

---

## 📜 License

This project is developed for educational and academic purposes. You may modify and extend it according to your requirements.

---

<p align="center">

**📚 BookNest – Making Libraries Smarter, One Seat at a Time.**

</p>
