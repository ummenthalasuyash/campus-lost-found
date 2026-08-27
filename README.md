# 🎒 Campus Lost & Found

### 🔎 A full-stack platform for reporting, discovering, and securely claiming lost items across a campus.

Ever found someone's bottle, bag, ID card, or headphones on campus and had absolutely no idea how to get them back to their owner?

**Campus Lost & Found** is a web application built to make that process simpler.

Users can report found items, browse available listings, submit ownership claims, provide verification details, and resolve claims through a finder-controlled approval workflow.

The project combines **React, Node.js, Express, SQLite, JWT authentication, REST APIs, and file uploads** into one complete full-stack application.

---

## ✨ What It Does

The platform follows a simple workflow:

```text
🔍 Find an Item
       ↓
📦 Report the Item
       ↓
🌐 Item Appears on Platform
       ↓
🙋 Potential Owner Submits Claim
       ↓
🧾 Ownership Information is Reviewed
       ↓
      ┌──────────────┐
      ↓              ↓
   ✅ APPROVE     ❌ REJECT
      ↓
🎉 Item Returned
```

Instead of allowing anyone to simply claim an item, the system introduces a verification step where the **original finder reviews the claim**.

---

# 🚀 Features

## 🔐 Authentication

Users can securely create accounts and access the platform.

- 📝 User registration
- 🔑 Login
- 🎟️ JWT-based authentication
- 🛡️ Protected routes
- 🔒 Authenticated API requests
- 👤 User-specific functionality

---

## 📦 Found Item Reporting

Found something on campus?

Users can create a listing with important information about the item.

Each listing can include:

- 🏷️ Item name
- 📂 Category
- 📝 Description
- 📍 Location found
- 🖼️ Item image
- 👤 Finder information

Images are uploaded through the backend using **Multer**.

---

## 🔎 Browse & Search

Users can explore currently available found items.

Features include:

- 🔍 Search items
- 🗂️ Filter by category
- 🖼️ Item image previews
- 📄 Detailed item information
- 🖥️ Fullscreen image preview

This makes it much easier to find a specific item without scrolling through random messages or campus groups.

---

## 🧾 Claim Request System

Think you've found your missing item?

Users can submit a claim request for an item.

Instead of immediately handing over the item, the application asks the claimant to provide **ownership verification information**.

```text
Potential Owner
      ↓
Submit Claim
      ↓
Provide Verification Details
      ↓
Finder Reviews Claim
```

---

## ✅ Finder-Based Verification

The person who originally reported the item is responsible for reviewing claims.

They can:

```text
👀 View Claim
      ↓
🧾 Review Information
      ↓
   ┌──┴──┐
   ↓     ↓
  ✅     ❌
Approve Reject
```

Only the **finder of that particular item** can approve or reject its claims.

This adds an authorization layer instead of treating every authenticated user as equally privileged.

---

## 🗃️ Returned Items

Once a claim is approved, the item is moved from the active listings into the **Returned Items** archive.

```text
📦 Available Item
       │
       │ Claim Approved
       ↓
🎉 Returned Item
```

This keeps active items separate from successfully resolved cases.

---

## 📊 Dashboard

The dashboard provides a quick overview of platform activity.

It can display information such as:

- 📦 Available items
- 🎉 Returned items
- 🧾 Claim activity
- 📈 Platform statistics

---

## 🖼️ Image Preview

Users can view uploaded item images in fullscreen mode.

Useful for visually identifiable objects such as:

🎒 Bags  
📱 Electronics  
🪪 ID Cards  
📚 Books  
🎧 Accessories  
🧴 Water Bottles  
✏️ Stationery  

---

# 🔐 Security

Security is handled at both the **authentication** and **authorization** levels.

## 🎟️ JWT Authentication

The application uses JSON Web Tokens to authenticate users.

```text
👤 User Login
      ↓
🔍 Credentials Validated
      ↓
🎟️ JWT Generated
      ↓
💻 Client Stores Authentication State
      ↓
📡 Protected API Request
      ↓
🛡️ Backend Validates Token
```

---

## 🛡️ Protected Routes

Routes that require authentication are protected using backend middleware.

Unauthenticated users cannot perform protected operations.

---

## 👮 Resource-Based Authorization

Being logged in doesn't automatically give a user permission to perform every action.

For example, a user cannot approve a claim simply because they are authenticated.

The backend verifies:

```text
Is the user authenticated?
        ↓
       YES
        ↓
Is the user the finder of this item?
        ↓
   ┌────┴────┐
   ↓         ↓
  YES        NO
   ↓         ↓
ALLOW      REJECT
```

This prevents unrelated users from manipulating the claim process.

---

# 🔄 Complete Application Workflow

### 1️⃣ Register

Create a new user account.

### 2️⃣ Login

Authenticate and access the application.

### 3️⃣ Report a Found Item

Use **Finder Mode** to report an item.

```text
Item Name
Category
Description
Location
Image
```

### 4️⃣ Browse Items

Other users can search and filter available items.

### 5️⃣ Submit a Claim

A potential owner submits a claim with verification information.

### 6️⃣ Review the Claim

The original finder reviews the submitted information.

### 7️⃣ Resolve the Claim

The finder chooses:

```text
✅ Approve
   ↓
🎉 Item Returned

❌ Reject
   ↓
📦 Item Remains Available
```

---

# 🏗️ System Architecture

The project follows a simple client-server architecture.

```text
┌─────────────────────────────┐
│        🌐 Browser           │
│                             │
│       React Frontend        │
│                             │
│ Pages • Components • UI     │
└──────────────┬──────────────┘
               │
               │ HTTP / REST API
               ▼
┌─────────────────────────────┐
│      ⚙️ Express Backend     │
│                             │
│ Authentication              │
│ Authorization               │
│ Business Logic              │
│ File Uploads                │
│ REST API                    │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│        🗄️ SQLite            │
│                             │
│ Users                       │
│ Items                       │
│ Claims                      │
│ Returned Items              │
└─────────────────────────────┘
```

---

# 📁 Project Structure

```text
campus-lost-found/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── campus_lnf.db
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   │
│   └── src/
│       │
│       ├── components/
│       │   └── Navbar.js
│       │
│       ├── pages/
│       │   ├── LandingPage.js
│       │   ├── Login.js
│       │   ├── Register.js
│       │   ├── Dashboard.js
│       │   ├── FinderMode.js
│       │   ├── LoserMode.js
│       │   ├── ClaimPage.js
│       │   ├── ReviewClaims.js
│       │   └── ReturnedItems.js
│       │
│       ├── services/
│       │
│       ├── App.js
│       └── index.js
│
└── README.md
```

---

# 🧰 Tech Stack

### 🎨 Frontend

- ⚛️ React.js
- 🧭 React Router
- 🟨 JavaScript
- 🎨 CSS3

### ⚙️ Backend

- 🟢 Node.js
- 🚂 Express.js

### 🗄️ Database

- SQLite

### 🔐 Authentication

- JSON Web Tokens (JWT)

### 📤 File Uploads

- Multer

---

# 🌐 API Architecture

The backend exposes REST API endpoints for the application's core functionality.

```text
🔐 Authentication
   ├── Register
   └── Login

📦 Items
   ├── Create
   ├── Read
   ├── Search
   └── Filter

🧾 Claims
   ├── Submit
   ├── View
   ├── Approve
   └── Reject

🎉 Returned Items
   └── Archive
```

Protected endpoints use authentication middleware, while sensitive operations perform additional authorization checks.

---

# 💻 Running Locally

## 📋 Prerequisites

Make sure you have:

- Node.js
- npm
- Git

---

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/ummenthalasuyash/campus-lost-found.git

cd campus-lost-found
```

---

## 2️⃣ Start the Backend

Open a terminal:

```bash
cd backend

npm install

npm start
```

Backend:

```text
http://localhost:5000
```

---

## 3️⃣ Start the Frontend

Open another terminal:

```bash
cd frontend

npm install

npm start
```

Frontend:

```text
http://localhost:3000
```

---

# 🧪 Example Scenario

Imagine a student finds a **black backpack in the campus library**.

### 👤 Finder

They report:

```text
Item: Black Backpack
Category: Bags
Location: Library
Description: Black backpack with laptop compartment
Image: Uploaded
```

The item now appears in the available items section.

### 🙋 Potential Owner

Another student recognizes the backpack and submits a claim.

They provide ownership verification information.

### 🔍 Finder

The original finder reviews the claim.

If the information is convincing:

```text
🧾 Claim
   ↓
✅ Approved
   ↓
🎉 Item Returned
```

The backpack is moved into the **Returned Items** archive.

---

# 🧠 What I Learned / What This Project Demonstrates

This project was built to get hands-on experience with real full-stack application development.

### 🎨 Frontend

- React component architecture
- Client-side routing
- Form handling
- API integration
- State management
- Conditional rendering
- Responsive UI

### ⚙️ Backend

- REST API development
- Express middleware
- Authentication
- Authorization
- Request handling
- File uploads
- Database operations

### 🗄️ Database

- SQLite persistence
- User records
- Item records
- Claim records
- Returned item tracking

### 🔐 Security

- JWT authentication
- Protected API routes
- Resource-based authorization
- Finder-only claim management

---

# 🎯 Design Decisions

### Why SQLite?

SQLite keeps the project lightweight and easy to run locally while still providing relational data storage.

For the current scale of the application, it avoids unnecessary database infrastructure.

### Why JWT?

JWT provides a straightforward way to authenticate API requests while keeping the frontend and backend relatively independent.

### Why Finder-Based Approval?

The person who physically found and reported the item has the most immediate context for reviewing a claim.

This creates a simple verification workflow without requiring an administrator to manually approve every claim.

---

# ⚠️ Current Limitations

This project is currently designed as a **local/demo application**, not a production campus-wide deployment.

Current limitations include:

- No email verification
- No password reset
- Local SQLite database
- Local file storage
- No real-time notifications
- No admin moderation system
- No cloud image storage
- Limited fraud detection

A production deployment would require additional infrastructure, monitoring, security hardening, and privacy considerations.

---

# 🚀 Future Improvements

Some features I'd like to explore in future versions:

- [ ] 👨‍💼 Admin dashboard
- [ ] 📧 Email verification
- [ ] 🔑 Password reset
- [ ] 🔔 Email / push notifications
- [ ] ☁️ Cloud image storage
- [ ] 🔎 Advanced search
- [ ] 👤 User profiles
- [ ] 📍 Better campus location mapping
- [ ] 📱 QR-based item identification
- [ ] 🤖 AI-assisted ownership verification
- [ ] 📊 Analytics dashboard
- [ ] 📱 Mobile application

---

# 🎓 Project Goal

The goal was to build more than a basic CRUD application.

The project focuses on implementing a complete real-world workflow:

```text
🔐 Authentication
      ↓
📦 Item Reporting
      ↓
🔎 Item Discovery
      ↓
🧾 Claim Submission
      ↓
🔍 Ownership Verification
      ↓
🛡️ Authorization
      ↓
✅ Claim Resolution
      ↓
🎉 Item Returned
```

The result is a practical full-stack application designed around a problem that students actually encounter on campus.

---

# 👨‍💻 Author

### Suyash Ummenthala

Full-stack student developer interested in building practical applications and exploring modern software development.

---

## 📜 License

This project is available under the **MIT License**.

---