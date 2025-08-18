# 💻 Junior Developer Take-Home Coding Challenge  
**(Integrated Stack Edition)**

## 👇 Overview  
This challenge is designed to test your real-world programming skills using one or more technologies from our stack: **Laravel**, **React Native**, and **Google Apps Script**.

You are required to complete **at least one** of the following:

- **Option 1 (React Native or React)** – UI and local/persistent task tracking  
- **Option 2 (Laravel)** – Task tracking API backend  

If you complete **both Option 1 and Option 2**, you may attempt the optional **Option 3 (Apps Script)** integration.

---

## 🧩 Option 1: React Native App – Task Tracker UI

**🎯 Objective:**  
Create a mobile app that lets the user track the steps they’re taking to complete this challenge.

**📝 Requirements:**
- Allow the user to:
  - Create a task (e.g., “Set up Laravel project”, “Write API endpoint”)
  - Mark tasks as completed
  - View a list of tasks with status indicators (Complete, Not Complete)
- Store tasks locally using **component state** or **AsyncStorage**

**💡 Bonus:**
- Use a **styling library** (e.g., Tailwind for RN, Styled Components, Native Base)
- Use **React Navigation** to organize multiple screens
- Add more status indicators (In progress, Review, Pending, etc)

> ⚠️ **Note:** We do *not* expect you to send data directly from the React Native app to Google Apps Script due to CORS and deployment limitations in local development. Any Google Sheets integration should be handled via the backend (Laravel).

---

## 🔧 Option 2: Laravel API – Task Backend

**🎯 Objective:**  
Create a REST API to manage and persist task data.

**📝 Requirements:**
- Build a **CRUD API** for managing tasks (create, update, delete, list)
- Use migrations, validation, and models
- **Share a Postman collection** that demonstrates how to test your API endpoints

**💡 Bonus:**
- Implement a function that **sends task data to Google Sheets** (via an Apps Script webhook)
- **Deploy your API** (e.g., on Render, Laravel Forge, Heroku, or a personal server)

---

## 📊 Option 3: Google Apps Script – Sheet + Email Automation  
**(Optional – Only attempt if you complete both Option 1 & 2)**

**🎯 Objective:**  
Use Google Apps Script to log and report task data in a Google Sheet.

### Part 1: Sheet Logging  
- Create a Google Sheet named **"Developer Challenge Tracker"**
- Bind a Google Apps Script project to it
- Accept `POST` data from your Laravel backend into the sheet:
  - Task Title  
  - Description (optional)  
  - Status  
  - Timestamp

### Part 2: Email Reporting  
- Add a custom menu: **“Send Report”**
- When clicked, the script should:
  - Collect all **completed tasks**
  - Email the list to: **john@contractorsischool.com**
  - Mark them as “emailed” or archive them into a new sheet/tab


---

## ✅ Evaluation Criteria

| Area                  | What We're Looking For                                       |
|-----------------------|---------------------------------------------------------------|
| **Technical Accuracy**| Clean, functional code with basic error handling             |
| **Documentation**     | Clear README that explains setup, decisions, and limitations |
| **Creativity & UX**   | Polish, thoughtful UX touches, attention to design           |
| **Integration**       | Bonus points for combining React Native + Laravel + Apps Script |
| **API Testability**   | Use of Postman to demonstrate working endpoints              |
| **Deployment (Bonus)**| Deployed API or frontend is a strong plus                    |

---

## 📦 Submission Instructions

1. **Fork this repository**
2. Complete your project(s) in **separate GitHub repositories**:
   - One for **React Native**
   - One for **Laravel API**
3. In this repo’s fork, create or update a file called `SUBMISSION.md` (or edit `README.md`)
4. In that file, include:
   - Links to your GitHub repos
   - Live deployments (if any)
   - Postman collection link
   - Google Sheet & Apps Script (if you completed the optional challenge)

5. When done, submit a **Pull Request** to this repository with your submission file.

> 📌 You do not need to copy your code into this repository — just link to it.


---




