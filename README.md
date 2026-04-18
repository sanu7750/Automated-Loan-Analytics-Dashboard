# 💰 Automated Loan Analytics Dashboard

A simple web-based application that simulates loan approval decisions and provides real-time analytics on applications.

## 🚀 Overview

This project allows users to:

* Submit loan applications
* Get instant approval/rejection decisions
* View decision confidence levels
* Track application statistics in real time

It mimics a basic **loan evaluation system** using rule-based logic (which can later be upgraded to a machine learning model).

---

## 🧠 How It Works

The system evaluates loan applications based on:

* **Credit Score**
* **Monthly Income**
* **Requested Loan Amount**
* **Employment Type**

### Decision Logic:

* ✅ Approved if:

  * Credit score > 700 AND income is sufficient relative to loan
* ⚖️ Conditionally approved:

  * Credit score > 650
* ❌ Rejected otherwise

A **confidence score** and **top influencing factor** are also displayed.

---

## 📊 Features

* 📝 Loan application form
* ⚡ Instant decision (Approved / Rejected)
* 📈 Real-time analytics dashboard:

  * Total applications
  * Approved count
  * Rejected count
* 🕒 Recent decision history
* 🎯 Confidence score display
* 💡 Clean and responsive UI

---

## 🖥️ How to Run

1. Download or clone the repository

2. Open the file:

   ```
   loan-analytics.html
   ```

3. Run it in any modern browser (Chrome, Edge, Firefox)

No installation or backend required.

---

## 🛠️ Tech Stack

* HTML
* CSS
* JavaScript (Vanilla)

---

## 📌 Future Improvements

* Replace rule-based logic with a machine learning model
* Add data persistence (local storage or database)
* Visual charts (using Chart.js or similar)
* User authentication system
* Export reports (PDF/CSV)

---

## 📷 Screenshot (Optional)

*Add a screenshot of your UI here for better presentation*

---

## 📄 License

This project is open-source and free to use.

---

## 👨‍💻 Author

Created by **sanu7750**
