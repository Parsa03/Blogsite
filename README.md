# 📝 WeblogSite — Django Blog Platform

A full-featured blog web application built with **Django**, designed with a clean multi-app architecture. It includes user authentication, post creation, and a structured blogging system with media support.

---

## 🚀 Features

* 👤 User registration and authentication system
* 📝 Create, view, and manage blog posts
* 🖼️ Media upload support for post images
* 📃 Clean post listing interface
* 🔐 Secure login system
* 🎨 Custom UI with HTML, CSS, and JavaScript
* 🧩 Modular Django apps (`posts`, `users`)

---

## 🖼️ Project Screenshots

### 📌 Post List Page

![Post List](weblogsite/post.png)

The main feed where all blog posts are displayed in a structured layout.

---

### 🔐 Login Page

![Login](weblogsite/login.png)

Secure authentication page for returning users.

---

### 🆕 Register Page

![Register](weblogsite/user-register.png)

Simple and user-friendly registration interface.

---

### ✍️ Create New Post

![New Post](weblogsite/new-post.png)

Interface for creating and publishing blog posts with media support.

---

## 🏗️ Project Structure

```
weblogsite/
│
├── manage.py
├── db.sqlite3
├── media/                 # Uploaded images
├── static/                # CSS & JS
├── templates/             # Base templates
│
├── posts/                 # Blog post app
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│
├── users/                 # Authentication app
│   ├── views.py
│   ├── models.py
│   ├── urls.py
│
└── weblogsite/            # Project config
    ├── settings.py
    ├── urls.py
```

---

## ⚙️ Tech Stack

* Python 🐍
* Django 🌿
* SQLite 🗄️
* HTML / CSS 🎨
* JavaScript ⚡

---

## 🔧 Installation

```bash
# Clone repository
git clone https://github.com/Parsa03/Blogsite.git

# Enter project folder
cd weblogsite

# Create virtual environment
python -m venv venv

# Activate it
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Start server
python manage.py runserver
```

---

## 📌 Notes

* Media files are stored locally in `/media`
* Make sure `DEBUG = True` for development
* SQLite is used as default database


---

## 👨‍💻 Author

Built by **Parsa**
A Django developer focused on building real-world web applications 🚀
