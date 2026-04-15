# HNG Stage 1: Personal API

## Project Description
[cite_start]This project is a minimal backend API built as part of the **HNG Stage 1 DevOps Track**. The primary goal is to demonstrate the ability to build a functional API, deploy it on a cloud server (VPS), and configure an **Nginx reverse proxy** for public access. 

[cite_start]The application is built using **Python (FastAPI)** and is managed by **systemd** to ensure the service remains persistently running.

---

## Live Deployment
- [cite_start]**Public API URL:** `http://whenigetmydeploymentworking.com`

---

## Endpoints & Expected Responses
[cite_start]All endpoints return a `200 OK` status code and `Content-Type: application/json`[cite: 7, 11, 41].

### 1. Root Endpoint
- **URL:** `/`
- **Method:** `GET`
- **Response:**
```json
{
  "message": "API is running"
}
```

### 2. Health Check
- **URL:** `/health`
- **Method:** `GET`
- **Response:**
```json
{
  "message": "healthy"
}
```

### 3. Personal Info
- **URL:** `/me`
- **Method:** `GET`
- **Response:**
```json
{
  "name": "Adepitan Adetunji",
  "email": "adepitan.cinqagmail.com",
  "github": "https://github.com/Masterpitan"
}
```

---

## 💻 Local Setup Instructions
[cite_start]To run this project locally for testing, follow these steps[cite: 10, 58, 76]:

### 1. Prerequisites
- Python 3.x installed
- Git installed

### 2. Clone the Repository
```bash
git clone https://github.com/yourusername/your-repo-name.git (not pushed yet, I will update soon)
cd your-repo-name
```

### 3. Set Up Virtual Environment
```bash
# Create environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Linux/Mac)
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Run the Application
```bash
uvicorn main:app --reload
```
[cite_start]The API will be available at `http://127.0.0.1:8000`[cite: 66].

---

## 🛡️ Deployment Details
- [cite_start]**Infrastructure:** Provisioned on a cloud VPS[cite: 9].
- [cite_start]**Process Management:** Managed by `systemd` for auto-restart on failure or reboot[cite: 35].
- [cite_start]**Reverse Proxy:** **Nginx** listens on port 80 and proxies traffic to the internal application port[cite: 9, 37].
- [cite_start]**Response Time:** Optimized to respond in under **500ms** to satisfy automated bot checks[cite: 8, 11, 52].

---

### 📂 Project Structure
```text
.
├── main.py            # FastAPI application code
├── requirements.txt   # Project dependencies
├── .gitignore         # Prevents venv and cache uploads
└── README.md          # Project documentation
[cite_start]