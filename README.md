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

Manas Patil
