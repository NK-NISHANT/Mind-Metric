# MindMetric 🧠

A hybrid web-to-desktop application designed to assess cognitive performance while enforcing digital wellness limits[cite: 11]. This system utilizes a centralized web dashboard to manage user telemetry, launch standalone desktop cognitive games asynchronously, and generate dynamic performance reports[cite: 11].

## 🛠️ Technology Stack
* **Backend:** Python 3.x, Flask WSGI Server[cite: 11]
* **Database:** MongoDB (using PyMongo) with local JSON fallback storage[cite: 11]
* **Game Development:** Pygame / pygame-ce for standalone desktop execution[cite: 11]
* **Frontend:** HTML5, CSS3, JavaScript, Flask Templates/Jinja2[cite: 11]
* **Security & Auth:** Flask sessions, bcrypt password hashing, python-dotenv[cite: 11]
* **Reporting:** FPDF library for dynamic PDF generation[cite: 11]

## ✨ Core System Features
* **Wellness Guard Engine:** Tracks "Focus Load" (total recorded playtime) and enforces custom daily usage limits, actively intercepting and blocking game execution if limits are exceeded[cite: 11].
* **Multi-Process Node Execution:** The Flask backend utilizes Python's `subprocess.Popen()` method to asynchronously launch standalone Pygame desktop modules (like Sudoku or Snake) directly from the web browser[cite: 11].
* **Secure Score API:** Game nodes communicate back to the Flask backend using a score submission endpoint, which utilizes signed game tokens to verify and securely store final scores in MongoDB[cite: 11].
* **Telemetry Reporting:** Features an internal reporting engine (MADS) that fetches user session data, simulated cognitive indicators, and wellness status to generate a downloadable PDF report on the fly[cite: 11].
* **Robust Authentication:** Implements a complete user registration and login system protected by bcrypt hashing and secure session management[cite: 11].
* **Dynamic Leaderboards:** Aggregates data from the `daily_usage` database collection to display real-time, sorted top performers on the central dashboard[cite: 11].

## 🏗️ System Architecture
MindMetric operates as a hybrid local software system[cite: 11]. The Flask web interface acts as the primary control plane, managing the local MongoDB connections and tracking user sessions[cite: 11]. When a user launches a cognitive game (Node), it executes as a separate desktop window outside the browser, eventually communicating its telemetry back to the central Flask API[cite: 11].

---
*Note: The complete source code, alongside the formal academic architectural blueprints and system requirements documentation, is currently being migrated to this repository from an offline device and will be available shortly.*
