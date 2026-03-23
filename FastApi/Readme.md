## 🚀 FastAPI Notes

### 🔹 What is FastAPI?

* FastAPI is a **modern, high-performance web framework** for building APIs using Python
* It is mainly used for:

  * Backend development
  * REST APIs
  * High-speed applications

---

## 🔹 Virtual Environment (venv)

### 👉 Why do we need it?

* To install packages **locally per project**
* Avoids conflicts between different projects
* Keeps dependencies isolated and clean

---

### 🔹 Create Virtual Environment

```bash
python -m venv myenv
```

* `python` → runs Python
* `-m` → runs a module
* `venv` → module to create virtual environment
* `myenv` → environment name

---

### 🔹 Activate Virtual Environment

#### Windows:

```bash
myenv\Scripts\activate
```

* Switches Python & pip to use this environment
* You will see `(myenv)` in terminal

---

### 🔹 Deactivate Virtual Environment

```bash
deactivate
```

* Returns to global Python

---

## 🔹 Pip (Package Installer)

* `pip` = Python package installer
* Used to install libraries

### Example:

```bash
pip install fastapi
```

* Installs packages inside the active environment

---

## 🔹 Uvicorn (Server)

* Uvicorn is a **server used to run FastAPI applications**

### 👉 What it does:

* Listens for incoming requests
* Passes requests to FastAPI
* FastAPI processes the logic
* Sends the response back to the client

### Example:

```bash
uvicorn main:app --reload
```
- It runs FastAPI app from main.py using Uvicorn with auto-reload

---

## 🔥 Key Points

* One project → One virtual environment
* Python is installed globally only once
* Virtual environment creates isolated setup
* FastAPI handles backend logic
* Uvicorn runs the server and handles requests

---

## 🔹 Summary

* FastAPI → Backend framework (logic)
* venv → Isolated environment
* pip → Package installer
* Uvicorn → Server (handles request & response flow)

## Pydantic 

* Pydantic is used for data validation, type enforcement, and parsing (conversion)
