# Smartest Contact Book

## 1. Project Overview

Smartest Contact Book is a full-stack web application developed using the MERN stack. The main objective of this project is to help users manage their contact information in one place.

Users can register, log in, add contacts, view saved contacts, update contact details and delete contacts through a user-friendly web interface.

## 2. Problem Statement

Managing contact information manually can be difficult and time-consuming. Users may find it challenging to organize, update and maintain contact details.

Smartest Contact Book provides a centralized digital platform to store and manage contact information easily.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| HTML | Webpage structure |
| CSS | Styling and design |
| Node.js | Backend runtime |
| Express.js | Backend API development |
| MongoDB | Database management |
| Mongoose | Database connectivity and schemas |
| Axios | Frontend and backend communication |
| JWT | Authentication |
| Bcrypt.js | Password hashing |
| Nodemailer | Email OTP delivery |
| React Router | Page navigation |
| Vite | Frontend development server |

## 4. Key Features

- User Registration
- Email OTP Verification
- User Login
- Password Hashing
- JWT-based Authentication
- Add New Contacts
- View Contact Details
- Update Contact Information
- Delete Contacts
- User Profile Management
- Dashboard
- User Management
- Query and Feedback Management
- Light and Dark Mode

## 5. Project Architecture

The application consists of three main layers:

**Frontend:** React.js provides the user interface and handles user interactions.

**Backend:** Node.js and Express.js process requests and manage application logic.

**Database:** MongoDB stores user details, contact information and submitted queries.

### Application Flow

React Frontend → Axios → Express.js API → Controller → Mongoose → MongoDB

## 6. Project Folder Structure

```text
Smartest-Contact-Book/
│
├── UserFrontend/
│   ├── src/
│   │   ├── api/
│   │   ├── Auth/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── Assests/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── UserBackend/
│   ├── configs/
│   ├── controller/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
└── README.md
```

## 7. Database Collections

### User Collection
- Username
- Email
- Phone Number
- Password
- Gender
- Date of Birth
- Address
- Verification Status

### Contact Collection
- Full Name
- Email
- Phone Number
- Location
- User ID

### Query Collection
- User ID
- Username
- User Email
- Message

## 8. Installation and Setup

### Prerequisites
- Node.js LTS
- npm
- MongoDB Atlas
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 2: Backend Setup

```bash
cd UserBackend
npm install
```

Create a `.env` file inside the UserBackend folder and configure:

```env
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_secret_key
EMAIL_USER=your_email
EMAIL_PASS=your_gmail_app_password
PORT=8000
```

### Step 3: Start Backend

```bash
npm run dev
```

### Step 4: Frontend Setup

Open another terminal:

```bash
cd UserFrontend
npm install
```

### Step 5: Start Frontend

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the application.

## 9. API Communication

Axios is used to communicate between the React frontend and Express backend.

The backend provides API endpoints for:

- User Authentication
- Contact Management
- Profile Management
- Query Management

## 10. Future Enhancements

- Improve authentication and authorization.
- Add contact search and filtering.
- Add contact categories.
- Improve application security.
- Implement automated testing.

## 11. Learning Outcomes

Through this project, I gained an understanding of:

- Full-stack web application development.
- Frontend and backend integration.
- REST API communication.
- MongoDB database operations.
- User authentication.
- CRUD operations.
- React component development.

## 12. Author

**Jayanth**

Project Name: Smartest Contact Book

Technology Stack: MERN Stack
