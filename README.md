StreakUp – Gamified Habit Tracking Application

StreakUp is a gamified habit-tracking web application designed to help users build consistent habits, track daily progress, and stay motivated through streaks, leaderboards, and group challenges.

🚀 Features

- Habit Management: Create, view, update, and delete personal habits.
- Daily Progress Tracking: Track habit completion and maintain daily streaks.
- Gamification: Encourage consistency through leaderboards and group challenges.
- Progress Analytics: Visualize habit performance and consistency using interactive charts.
- User Authentication: Secure registration and login using JWT-based authentication.
- Dashboard: Monitor habits and track overall progress.

🛠️ Tech Stack

Technology| Purpose
React.js| Frontend development
Node.js| Backend runtime
Express.js| REST API development
MongoDB| Database
JWT| User authentication
Chart.js| Data visualization

🏗️ Architecture

StreakUp follows a MERN-based architecture:

1. Frontend: React.js provides the user interface.
2. Backend: Node.js and Express.js handle API requests and application logic.
3. Database: MongoDB stores user and habit-related information.
4. Authentication: JWT secures authenticated routes and user sessions.
5. Analytics: Chart.js visualizes habit progress and consistency.

⚙️ Installation & Setup

Prerequisites

- Node.js
- npm
- MongoDB

1. Clone the repository

git clone <repository-url>
cd StreakUp

2. Install dependencies

Install frontend and backend dependencies according to their respective project directories.

npm install

3. Configure environment variables

Create a ".env" file in the backend directory.

PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

4. Run the application

Start the backend and frontend using the scripts configured in their respective "package.json" files.

📊 Key Functionalities

- Habit CRUD operations.
- Daily habit completion tracking.
- Streak maintenance.
- Group-based habit challenges.
- Leaderboard-based engagement.
- Analytics and progress visualization.

🎯 Objective

The primary objective of StreakUp is to make habit-building engaging and measurable by combining productivity tools with gamification elements.

👩‍💻 Technologies & Concepts

React.js | Node.js | Express.js | MongoDB | JWT Authentication | REST APIs | Chart.js | CRUD Operations

---

StreakUp – Build habits. Maintain streaks. Stay consistent.
