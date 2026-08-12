# ResTrack

A responsive personal finance tracker built with HTML, CSS and JavaScript to help users manage income, expenses, savings, budgets and financial analytics in one place.

## 🚀 Live Demo

[Open ResTrack](https://bharambepratik-08.github.io/ResTrack---Expense-Tracker-Web/)

## 📌 About

ResTrack is a frontend-based personal finance management application designed to make everyday money tracking simple and visual.

Users can record their financial transactions, monitor their balance, track savings and budgets, and view analytics to understand their spending patterns.

The application stores data locally in the browser, so the user's financial data can persist between sessions without requiring a backend server.

## ✨ Features

### 📊 Dashboard

* Total balance overview
* Monthly income
* Monthly expenses
* Total savings
* Recent transactions
* Spending/category insights
* Budget information
* Savings information

### 💰 Transactions

Users can add:

* Income
* Expenses
* Savings

Each transaction can contain information such as:

* Amount
* Merchant
* Category
* Date
* Payment method
* Optional note

### 📈 Analytics

ResTrack provides visual financial analytics including:

* Monthly income
* Monthly expenses
* Monthly savings
* Spending patterns
* Category-based analysis
* Daily average expense

Charts are powered by Chart.js.

### 🎯 Budgets

Users can create and monitor budgets for different spending categories and track their progress.

### 💎 Savings

Users can record savings and monitor their saving progress.

### ⚙️ Settings

The application includes settings for managing the user experience and stored application data.

### 🔔 Notifications

ResTrack provides feedback for important user actions so users know when an operation has been completed.

### 📱 Responsive Design

The interface is designed to work across:

* Desktop
* Tablet
* Mobile

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript
* Chart.js
* Font Awesome
* Google Fonts
* LocalStorage API

## 💾 Data Storage

FinTrack currently uses the browser's `localStorage` to store transaction and application data.

This means:

* No account is required
* No backend is required
* Data remains available in the same browser unless it is cleared
* Financial data is stored locally on the user's device

## 📂 Project Structure

```text
ResTrack/
│
├── CSS/
│   ├── analytic.css
│   ├── budget.css
│   ├── dashboard.css
│   ├── default.css
│   ├── default-mobile.css
│   ├── default-tab.css
│   ├── setting.css
│   └── transaction.css
│
├── JS/
│   ├── add-data_expense.js
│   ├── add-data-income.js
│   ├── add-data-saving.js
│   ├── analytics_chart.js
│   ├── analytics-sum.js
│   ├── budget-data-add.js
│   ├── budget-print.js
│   ├── cate_breakdown.js
│   ├── dashboard-ana.js
│   ├── dash-cato-char.js
│   ├── notifi.js
│   ├── print-transaction.js
│   ├── recent-budget.js
│   ├── recent-transaction.js
│   ├── responsive.js
│   ├── script.js
│   ├── special_saving_add_data.js
│   ├── special_saving_data_print.js
│   └── spec-printing-data-dash.js
│
├── index.html
│
└── README.md
```

## 🎨 Design Goals

FinTrack was designed around three main ideas:

1. **Simple** — adding financial data should be quick.
2. **Visual** — users should be able to understand their finances through summaries and charts.
3. **Practical** — the application should provide useful financial information rather than simply storing transactions.

## 👨‍💻 Author

**Pratik Ravindra Bharambe**

GitHub: [@bharambepratik-08](https://github.com/bharambepratik-08)

## 📄 License

This project is intended for educational and personal development purposes.
