# GameHub

GameHub is a comprehensive, full-stack Steam-like game distribution platform. It provides users with a seamless experience to discover, purchase, and manage their favorite games, while offering administrative tools for platform management.

## Features

- **User Authentication:** Secure registration and login system.
- **Game Store & Library:** Browse available games, view detailed game pages, add to cart, and manage your personal game library.
- **Community & Reviews:** Users can leave reviews for games, interact with community features, and add friends.
- **Wallet System:** Deposit funds and purchase games securely using a virtual wallet balance.
- **Admin Panel:** Administrative interface to add, remove, and manage games and user data.

## Tech Stack

**Frontend:**
- React 19
- React Router DOM
- Vite (Build Tool & Dev Server)
- Vanilla CSS for styling

**Backend:**
- PHP (REST API endpoints for handling business logic)
- User session management and secure transactions

**Database:**
- MySQL / MariaDB (Relational database management)

## Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

- Node.js (for running the frontend)
- XAMPP / WAMP or any local server environment with PHP and MySQL support.

### Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mEnisTokmak/GameHub.git
   ```

2. **Database Setup:**
   - Open your MySQL management tool (e.g., phpMyAdmin).
   - Import the `GameHub_DB.sql` file to create the necessary database, tables, and initial mock data.

3. **Backend Setup:**
   - Move the `backend` folder to your local server's root directory (e.g., `htdocs` for XAMPP).
   - Ensure the database connection details in `backend/db_connect.php` match your local MySQL credentials.

4. **Frontend Setup:**
   - Navigate into the frontend directory:
     ```bash
     cd frontend
     ```
   - Install dependencies:
     ```bash
     npm install
     ```
   - Start the development server:
     ```bash
     npm run dev
     ```

## License
This project is for educational purposes.
