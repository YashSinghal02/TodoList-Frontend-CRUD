# 📝 TodoList – CRUD Application

A responsive and user-friendly Todo List application built with **React.js** that helps users create, manage, update, and track their daily tasks. It includes a color-coded task status system and deadline tracking functionality to help users identify urgent and overdue tasks easily.

## ✨ Features

- ➕ **Create Tasks** – Add tasks with titles, descriptions, and deadlines.
- 📋 **View Tasks** – Display and manage all created tasks.
- ✏️ **Update Tasks** – Edit task details before their deadlines.
- 🗑️ **Delete Tasks** – Remove tasks that are no longer required.
- 🎨 **Color-Coded Task Status** – Identify task urgency through different colors.
- ⏳ **Deadline Tracking** – Calculate remaining days, hours, and minutes before a deadline.
- 🚨 **Overdue Detection** – Automatically identify tasks whose deadlines have passed.
- 🔒 **Edit Restriction** – Disable editing for overdue tasks.
- 🔐 **User Authentication** – Login and signup interface.
- 🔔 **Toast Notifications** – Display feedback through interactive notifications.
- 📱 **Responsive Design** – User-friendly interface across different screen sizes.

## 🎨 Color-Coded Task Status

Tasks are automatically categorized according to their remaining deadline.

| Status | Color | Condition |
|---|---|---|
| 🟢 Active | Green | More than 4 days left |
| 🟡 Urgent | Yellow | 2–4 days left |
| 🔴 Due Soon | Red | Today or tomorrow |
| 🔴 Overdue | Red | Deadline has passed |

The application also displays the remaining hours and minutes for tasks approaching their deadlines.

## 📸 Screenshots

### 🏠 Home Page
![Home Page](screenshots/home.png)

### ➕ Add Task
![Add Task](screenshots/Add.png)

### 🔐 Login Page
![Login Page](screenshots/login.png)

### 📝 Signup Page
![Signup Page](screenshots/signup.png)

## 🛠️ Tech Stack

**Frontend:**
- React.js 19
- Tailwind CSS 4
- React Router DOM
- React Hook Form

**Libraries & Tools:**
- Axios
- Day.js
- React Icons
- React Hot Toast
- Vite

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YashSinghal02/TodoList-Frontend-CRUD.git
```

### 2. Navigate to the Project Directory

```bash
cd TodoList-Frontend-CRUD
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

## 📂 Project Structure

```text
TodoList-Frontend-CRUD/
│
├── public/
├── screenshots/
│   ├── Add.png
│   ├── home.png
│   ├── login.png
│   └── signup.png
│
├── src/
│
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## 🎯 Project Objective

The main objective of this project is to understand and implement CRUD operations using React.js, integrate APIs using Axios, manage forms, handle date and time calculations using Day.js, and develop a dynamic color-coded deadline tracking system.

## 👨‍💻 Author

**Yash Singhal**

Full Stack Developer | MERN Stack

- GitHub: [@YashSinghal02](https://github.com/YashSinghal02)
- LinkedIn: [Yash Singhal](https://linkedin.com/in/yashsinghal01)
- Portfolio: [yashsinghal.co.in](https://portfolio.yashsinghal.co.in/)

---

⭐ If you find this project useful, consider giving it a star!
