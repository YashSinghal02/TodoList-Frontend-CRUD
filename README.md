# 📝 TodoList – CRUD Application

A responsive Todo List application built with **React.js** that helps users create, manage, update, and track their daily tasks. It includes a color-coded priority and deadline tracking system to help users identify urgent and overdue tasks easily.

## ✨ Features

- ➕ **Create Tasks** – Add tasks with titles, descriptions, and deadlines.
- 📋 **View Tasks** – Display and manage all created tasks.
- ✏️ **Update Tasks** – Edit task details before their deadlines.
- 🗑️ **Delete Tasks** – Remove unwanted tasks.
- 🎨 **Color-Coded Priority System** – Identify task urgency through different colors.
- ⏳ **Deadline Tracking** – Calculate remaining days and time before a deadline.
- 🚨 **Overdue Detection** – Automatically identify overdue tasks.
- 🔒 **Edit Restriction** – Disable editing for overdue tasks.
- 🔔 **Toast Notifications** – Display feedback using interactive notifications.
- 📱 **Responsive Design** – User-friendly interface across different screen sizes.

## 🎨 Color-Coded Task Status

Tasks are automatically categorized according to their remaining deadline.

| Status | Color | Condition |
|---|---|---|
| Active | 🟢 Green | More than 4 days left |
| Urgent | 🟡 Yellow | 2–4 days left |
| Due Soon | 🔴 Red | Today or tomorrow |
| Overdue | 🔴 Red | Deadline has passed |

The application also displays the remaining hours and minutes for tasks approaching their deadlines.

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

## 📸 Screenshots

<!-- Add application screenshots here -->

## 🚀 Getting Started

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

## 🎯 Project Objective

The main objective of this project is to understand CRUD operations in React.js, API integration using Axios, form handling, date and time calculations using Day.js, and implementing a dynamic color-coded deadline management system.

## 👨‍💻 Author

**Yash Singhal**

- GitHub: [@YashSinghal02](https://github.com/YashSinghal02)
- LinkedIn: [Yash Singhal](https://linkedin.com/in/yashsinghal01)
- Portfolio: [yashsinghal.co.in](https://portfolio.yashsinghal.co.in/)

---

⭐ If you find this project useful, consider giving it a star!
