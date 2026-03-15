# Vue Money Tracker (Redesigned)

A redesigned and slightly enhanced version of the original **Expense Tracker** project by Brad Traversy.  
This application allows users to track their income and expenses, calculate balances, and manage transactions with persistent storage using the browser's `localStorage`.

The project focuses on practicing **Vue 3 Composition API**, component-based architecture, and reactive state management.

---

## Technologies

- Vue 3
- Vue Composition API
- Vite
- JavaScript (ES6+)
- HTML5
- CSS3

---

## Packages

- vue-toastification

Used to display toast notifications for user actions such as adding or deleting transactions.

---

## Core Concepts Used

- `ref()` for reactive state
- `computed()` for derived values
- `onMounted()` lifecycle hook
- component communication via `props` and `emit`
- browser `localStorage` for persistent data
- modular component structure

---

## Features

### Transaction Management

- Add new transactions
- Delete existing transactions
- Each transaction contains:
  - unique id
  - description
  - amount (positive for income, negative for expense)

### Balance Calculations

The application automatically calculates:

- **Total Balance**
- **Total Income**
- **Total Expenses**

These values update reactively whenever transactions change.

### Local Storage Persistence

Transactions are stored in **localStorage** so the data remains available after page refresh.

Process:

- When the app loads, transactions are retrieved from `localStorage`
- When a transaction is added or deleted, data is saved again

### Capitalized Transaction Titles

User input for transaction text is automatically formatted so that the first letter of each word is capitalized.

Example: coffee shop -- Coffee Shop / grocery shopping -- Grocery Shopping

### Toast Notifications

Visual feedback is provided for user actions:

- Transaction successfully added
- Transaction successfully deleted

---

## Application Components

The application is split into reusable components:

- **Header**
  - Displays the application title

- **Balance**
  - Shows total account balance

- **IncomeExpenses**
  - Displays income and expense totals separately

- **TransactionList**
  - Lists all transactions
  - Allows deletion of transactions

- **AddTransaction**
  - Form for creating new transactions

---

## Screenshots

Desktop Screenshot ![Desktop Screenshot](MoneyTrackerDesktopScreenshot.png)
Toast Notification Screenshot ![Toast Screenshot](ToastScreenshot.png)
Mobile Screenshot ![Mobile Screenshot](MoneyTrackerMobileScreenshot.png)

## Live Preview

Live Preview: <br />
https://dancing-muffin-5d91ec.netlify.app/

# .

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```
