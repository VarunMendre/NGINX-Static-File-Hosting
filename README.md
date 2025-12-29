# NGINX Static File Hosting

## 📌 Project Overview
This project demonstrates **static file hosting using NGINX** with a clear focus on understanding **core NGINX concepts** rather than application development.

The goal of this project is to master:
- NGINX configuration structure
- `server` and `location` blocks
- Static file serving
- `try_files` behavior
- `autoindex` usage
- Custom error handling
- Multi-domain setup (frontend + backend)

This project is intentionally kept **simple and backend-free** to remove distractions and deeply understand how NGINX works internally.

---

## 🎯 What This Project Covers

✔ Hosting a frontend static website using NGINX  
✔ Hosting a backend-style file server using NGINX  
✔ Multiple `server` blocks (virtual hosts)  
✔ Multiple `location` directives with different behaviors  
✔ `try_files` for safe file resolution  
✔ Directory listing using `autoindex`  
✔ Exact-match and prefix-based routing  
✔ Custom error pages  

---

## 🧱 Architecture Overview

```
Client Browser
      │
      ▼
   NGINX
  ┌───────────────┐
  │ Frontend Host │  → myapp.com
  │ Static Files  │
  └───────────────┘
          │
          ▼
  ┌────────────────┐
  │ Backend Host   │  → api.myapp.com
  │ File Listing   │
  └────────────────┘
```

NGINX acts as:
- A **static file server** for frontend content
- A **file listing server** for backend resources

---

## 📂 Folder Structure

```
/var/www
├── client-folder
│   ├── index.html
│   ├── images/
│   ├── media/
│   └── error.html
│
└── server-folder
    ├── abouts.html
    ├── reference.html
    ├── ref.html
    ├── downloads/
    └── backend_error.html
```

---

## 🌐 Domains Used

| Domain | Purpose |
|------|--------|
| `myapp.com` | Frontend static website |
| `api.myapp.com` | Backend-style file server |

---

## ⚙️ NGINX Configuration Summary

### Frontend Server (`myapp.com`)
- Serves static HTML, images, and media files
- Uses `try_files` to safely resolve requested URLs
- Returns a custom error page for invalid requests

### Backend Server (`api.myapp.com`)
- Displays directory listings using `autoindex`
- Supports exact file mapping
- Maps conceptual URLs to real files
- Provides a dedicated download directory
- Handles backend-specific errors gracefully

---

## 🔍 Key NGINX Concepts Demonstrated

### 1️⃣ `server` Blocks
Used to host **multiple websites** on a single NGINX instance.

### 2️⃣ `location` Directives
Used to control how NGINX responds to **specific URL paths**.

Different types used:
- Prefix match (`/downloads/`)
- Exact match (`= /abouts.html`)

### 3️⃣ `try_files`
Ensures NGINX:
- Tries to find the requested file
- Falls back safely
- Avoids unexpected behavior

### 4️⃣ `autoindex`
Allows directory browsing when no index file exists.

### 5️⃣ Custom Error Pages
Improves user experience and debugging clarity.

---

## 🚀 How to Run This Project

1. Install NGINX
2. Place project files in `/var/www/`
3. Update your `nginx.conf` or site configuration
4. Add local DNS entries (or `/etc/hosts`)
5. Reload NGINX

```
sudo nginx -t
sudo systemctl reload nginx
```

---

## 🧠 Why This Project Matters

Most beginners **copy NGINX configs blindly**.

This project forces you to:
- Understand *why* `location` exists
- Understand *when* to use `try_files`
- Learn how URLs map to filesystem paths
- Debug common NGINX confusion

This knowledge is critical before moving to:
- Reverse proxy
- Node.js deployment
- Load balancing
- CI/CD pipelines

---

## 📈 Next Steps

- Use NGINX as a reverse proxy for Node.js
- Add HTTPS with SSL certificates
- Integrate CI/CD pipelines
- Enable caching and compression

---

## 🧑‍💻 Author

**Varun Mendre**  
Backend Developer | Node.js | DevOps Fundamentals

---

## ⭐ Final Note

⚠️ This project focuses on **concept clarity**, not features.

If you understand everything in this repo, you are **NGINX-ready for production-level backend deployment**.

---

Happy learning 🚀