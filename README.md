# MindMetric 🧠

A hybrid web-to-desktop application designed to assess cognitive performance while enforcing digital wellness limits[ ]. This system utilizes a centralized web dashboard to manage user telemetry, launch standalone desktop cognitive games asynchronously, and generate dynamic performance reports[ ].

## 🛠️ Technology Stack
* **Backend:** Python 3.x, Flask WSGI Server[ ]
* **Database:** MongoDB (using PyMongo) with local JSON fallback storage[ ]
* **Game Development:** Pygame / pygame-ce for standalone desktop execution[ ]
* **Frontend:** HTML5, CSS3, JavaScript, Flask Templates/Jinja2[ ]
* **Security & Auth:** Flask sessions, bcrypt password hashing, python-dotenv[ ]
* **Reporting:** FPDF library for dynamic PDF generation[ ]

## ✨ Core System Features
* **Wellness Guard Engine:** Tracks "Focus Load" (total recorded playtime) and enforces custom daily usage limits, actively intercepting and blocking game execution if limits are exceeded[ ].
* **Multi-Process Node Execution:** The Flask backend utilizes Python's `subprocess.Popen()` method to asynchronously launch standalone Pygame desktop modules (like Sudoku or Snake) directly from the web browser[ ].
* **Secure Score API:** Game nodes communicate back to the Flask backend using a score submission endpoint, which utilizes signed game tokens to verify and securely store final scores in MongoDB[ ].
* **Telemetry Reporting:** Features an internal reporting engine (MADS) that fetches user session data, simulated cognitive indicators, and wellness status to generate a downloadable PDF report on the fly[ ].
* **Robust Authentication:** Implements a complete user registration and login system protected by bcrypt hashing and secure session management[ ].
* **Dynamic Leaderboards:** Aggregates data from the `daily_usage` database collection to display real-time, sorted top performers on the central dashboard[ ].

## 🏗️ System Architecture
MindMetric operates as a hybrid local software system[ ]. The Flask web interface acts as the primary control plane, managing the local MongoDB connections and tracking user sessions[ ]. When a user launches a cognitive game (Node), it executes as a separate desktop window outside the browser, eventually communicating its telemetry back to the central Flask API[ ].

