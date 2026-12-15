# Mashriq Maghreb Compass

A web application built with **SvelteKit**, **Svelte 5**, **TypeScript**, and **Vite**.

## Tech Stack

* **Frontend & Framework:** Svelte 5, SvelteKit, Vite, TypeScript
* **Local Database:** SQLite (`better-sqlite3`)
* **Services & Notifications:** Firebase, Firebase Admin, Web Push (`web-push`)
* **Code Quality:** ESLint, Prettier, `svelte-check`

---

## Prerequisites

Before running the project on your computer, make sure you have the following installed:

* [Node.js](https://nodejs.org/) (recommended **v18 LTS** or higher)
* **npm** (included automatically with Node.js)
* [Git](https://git-scm.com/)

You can verify your installation by running:

```bash
node -v
npm -v
```

---

## How to Run Locally

Follow these steps to download and start the website on your computer:

### 1. Clone the repository

Open your terminal in the folder where you want to save the project and run:

```bash
git clone https://github.com/Prosciutto32/Mashriq_Maghreb_Compass.git
cd Mashriq_Maghreb_Compass
```

### 2. Install dependencies

Install all required packages using npm:

```bash
npm install
```

### 3. Configure environment variables (if required)

This project uses **Firebase** and **Web Push**. If a `.env.example` file is present in the repository, copy it to `.env` in the root directory and fill in your configuration keys (e.g., Firebase credentials, VAPID keys for push notifications, SQLite database path, etc.).

### 4. Start the development server

Run the following command:

```bash
npm run dev
```

Once started, open your browser and go to the URL shown in the terminal (usually):

```text
http://localhost:5173
```

The site will automatically reload whenever you save changes to the code.

---

## User Roles & Demo Credentials

The site includes 3 pre-configured user roles that you can use to log in and test different permissions: **Admin**, **Staff**, and **User**.

> **Password:** The password is the same for all three accounts: `123456`

### User
* **Email:** `user@gmail.com`
* **Permissions:**
  * Submit a request
  * Request a review/revision of a request
  * Edit their own profile

### Staff
* **Email:** `staff@gmail.com`
* **Permissions:**
  * Edit their own profile
  * Accept a request
  * Reject a request
  * Create a post on the home page
  * Delete posts on the home page

### Admin
* **Email:** `admin@gmail.com`
* **Permissions:**
  * Edit their own profile
  * Accept a request
  * Reject a request
  * Review/revise a request
  * Create a post on the home page
  * Delete posts on the home page
  * Promote a User to Staff and demote Staff to User
  * Delete a user
  * Edit the Mission section
  * Edit the Vision section
  * Manage Contacts (Create, Edit, Delete)
  * Manage Values (Create, Edit, Delete)
  * Manage About entries (Create, Edit, Delete)

---

## Useful Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the local development server |
| `npm run build` | Builds the application for production |
| `npm run preview` | Previews the production build locally (after `npm run build`) |
| `npm run check` | Runs TypeScript and Svelte type checking |
| `npm run check:watch` | Runs type checking in watch mode |
| `npm run lint` | Checks code formatting and linting with Prettier and ESLint |
| `npm run format` | Automatically formats all files with Prettier |

---

## Troubleshooting

* **Errors installing `better-sqlite3`:** This package may require native build tools if a prebuilt binary is not available for your Node.js version. Make sure you are using a recent LTS version of Node.js (e.g., Node 20 or 22). On Windows, you may need *Visual Studio Build Tools*.
* **Port 5173 already in use:** You can start the server on a different port by running `npm run dev -- --port 3000`.
