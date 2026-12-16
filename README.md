# 📸 Photography Studio Management System

## 1. Project Overview

The **Photography Studio Management System** is a web-based application developed using Python Flask and SQLite. It is designed to simplify and manage the daily operations of a photography studio.

The system helps studio administrators manage users, clients, staff, photography packages, bookings, payments, and photo galleries in one centralized platform.

Instead of maintaining records manually in registers or spreadsheets, this application provides a digital solution to organize studio information, reduce paperwork, and improve overall management.

## 2. Project Objectives

- To manage photography studio activities digitally.
- To maintain client information in a centralized database.
- To manage photography packages and their pricing.
- To schedule and manage photography bookings.
- To assign photographers and staff members to bookings.
- To maintain payment records.
- To upload and manage photographs in the gallery.
- To reduce manual work and save time.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| HTML5 | Web page structure |
| CSS3 | Website styling |
| JavaScript | Frontend interactions |
| SQLite | Database management |
| VS Code | Development environment |

## 4. Main Features

### 1. User Management
- Add new users.
- Manage user information.
- Maintain login details.
- Manage user roles.

### 2. Client Management
- Add new clients.
- View client details.
- Update client information.
- Delete client records.

### 3. Package Management
- Add photography packages.
- Set package prices.
- Add package descriptions.
- Manage package duration.
- View available packages.

### 4. Booking Management
- Create new photography bookings.
- Select clients and packages.
- Enter event details.
- Manage booking dates and locations.
- Track booking status.

### 5. Staff Management
- Maintain photographer and staff details.
- Store staff information.
- Manage staff assignments.

### 6. Booking Staff Management
- Assign staff members to bookings.
- Manage photographer assignments.
- View assigned staff for each booking.

### 7. Payment Management
- Record client payments.
- Store payment dates and amounts.
- Manage payment methods.
- Track payment status.
- Generate payment receipts.

### 8. Gallery Management
- Upload photographs.
- Store image details.
- Organize photographs according to bookings.
- Manage uploaded gallery images.

## 5. Database Tables

The project uses SQLite as its database.

| No. | Table Name | Description |
|---|---|---|
| 1 | users | Stores user login and role information. |
| 2 | clients | Stores client personal and contact details. |
| 3 | packages | Stores photography package details and prices. |
| 4 | booking | Stores client booking and event information. |
| 5 | staff | Stores photographer and staff information. |
| 6 | booking_staff | Maintains staff assignments for bookings. |
| 7 | payments | Stores payment transaction records. |
| 8 | gallery | Stores uploaded photograph details. |

**Database Name:** `studio.db`

## 6. Project Folder Structure

```text
MY.PROJECT/
│
├── app.py
├── config.py
├── models.py
├── database.py
├── requirement.txt
├── studio.db
│
├── database/
│   └── studio_management.sql
│
├── static/
│   ├── css/
│   │   ├── style.css
│   │   └── dashboard.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   ├── images/
│   │
│   └── uploads/
│       ├── gallery/
│       └── profile_photos/
│
└── templates/
    ├── base.html
    ├── login.html
    ├── dashboard.html
    │
    ├── users/
    ├── clients/
    ├── packages/
    ├── booking/
    ├── staff/
    ├── booking_staff/
    ├── payments/
    └── gallery/
```

## 7. Installation and Setup

Follow these steps to run the project on your computer.

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/photography-studio-management.git
```

### Step 2: Open Project Folder

```bash
cd photography-studio-management
```

### Step 3: Install Required Packages

```bash
pip install flask
```

### Step 4: Create the Database

Run the models file:

```bash
python models.py
```

This creates the SQLite database and its tables.

### Step 5: Run the Flask Application

```bash
python app.py
```

### Step 6: Open in Browser

```text
http://127.0.0.1:5000/
```

## 8. Real-World Application

Consider a photography studio that provides wedding photography, birthday photography, pre-wedding shoots, and other photography services.

A client contacts the studio to book a wedding photography package.

Using this system:

1. The administrator registers the client.
2. The administrator selects the required photography package.
3. A booking is created with the event date and location.
4. Photographers and staff members are assigned to the booking.
5. The client's payment details are recorded.
6. After the event, photographs are uploaded to the gallery.

This makes the complete photography studio management process easier and more organized.

## 9. Advantages

- Easy to use and manage.
- Reduces paperwork.
- Saves time.
- Centralized database.
- Easy client record management.
- Organized booking and payment records.
- Better staff assignment management.
- Digital photo gallery management.

## 10. Future Enhancements

- Online client registration.
- Email and SMS booking notifications.
- Online payment integration.
- Advanced reports and analytics.
- Client access to view and download photographs.
- Automatic booking reminders.
- Cloud-based photo storage.

## 11. Project Information

**Project Name:** Photography Studio Management System

**Project Type:** Internship Project

**Domain:** Web Development

**Backend:** Python Flask

**Frontend:** HTML, CSS, JavaScript

**Database:** SQLite

**Development Tool:** Visual Studio Code

## 12. Conclusion

The Photography Studio Management System provides a digital platform to manage photography studio operations efficiently. It brings client management, package management, bookings, staff assignments, payments, and photo gallery management together in one application.

The project demonstrates the practical implementation of Python Flask, SQLite database connectivity, web development, and database management concepts.
