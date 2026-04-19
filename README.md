# 📸 Back-End-Development-Pictures

## 🚀 Overview

This project implements a **Flask-based microservice** for managing pictures.
It provides REST APIs to **create, retrieve, update, and delete pictures**, along with health and count endpoints.

---

## 🛠️ Tech Stack

* Python 🐍
* Flask 🌐
* PyTest ✅
* REST API architecture

---

## ⚙️ Environment Setup

This project was initialized using the provided course template and configured successfully.

### 🧰 Setup Steps

1. Clone the repository:

```bash
git clone https://github.com/patilmanas915/Back-End-Development-Pictures.git
cd Back-End-Development-Pictures
```

2. Run the setup script:

```bash
bin/setup.sh
```

3. Activate the virtual environment:

```bash
source backend-pics-venv/bin/activate
```

---

### 🐍 Python Version

```text
Python 3.9.x
```

---

### 📦 Virtual Environment

```text
backend-pics-venv
```

✔ The setup script installs dependencies and prepares the development environment.
✔ The application runs successfully after setup.

---

## 📂 Features

* ✅ Health check endpoint (`/health`)
* ✅ Count endpoint (`/count`)
* ✅ Get all pictures (`/pictures`)
* ✅ Add new picture (`POST`)
* ✅ Update picture (`PUT`)
* ✅ Delete picture (`DELETE`)

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
python app.py
```

---

## 🧪 Testing

Run all tests using:

```bash
pytest
```

✔ All tests pass successfully:

* test_health
* test_count
* get pictures tests
* post, update, delete tests

---

## 📡 API Example

### Health Check

```bash
curl http://localhost:5000/health
```

Response:

```json
{"status":"OK"}
```

---

## 📌 Repository

🔗 https://github.com/patilmanas915/Back-End-Development-Pictures

---

## 👨‍💻 Author

**Manas Patil**
