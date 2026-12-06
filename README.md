# 🚀 Shortly | URL Shortener

A simple and user-friendly URL Shortener built using **Go (Golang), HTML, CSS, and JavaScript**.

Shortly converts long URLs into short, shareable links and provides features such as user authentication, URL history, QR code generation, and quick redirection.

## 🌐 Live Demo

**[Click Here to Visit Shortly](https://url-shortner1-0p08.onrender.com)**

## ✨ Features

- 🔗 **URL Shortening:** Convert long URLs into short links.
- 🔐 **User Authentication:** Register and log in securely.
- 🔒 **Password Hashing:** Protect passwords using bcrypt.
- 🎟️ **JWT Authentication:** Manage authenticated sessions.
- 📜 **URL History:** View previously shortened URLs.
- 📋 **Copy Link:** Copy shortened URLs with one click.
- 📱 **QR Code Generation:** Generate QR codes for short links.
- ↪️ **URL Redirection:** Redirect short links to original URLs.
- 🎨 **Modern UI:** Clean, dark-themed and responsive interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Go (Golang) | Backend |
| HTML5 | Structure |
| CSS3 | Styling |
| JavaScript | Frontend functionality |
| JWT | Authentication |
| bcrypt | Password hashing |
| Git & GitHub | Version control |
| Render | Deployment |

## 📂 Project Structure

```text
Shortly/
│
├── backend/
│   ├── main.go
│   ├── go.mod
│   ├── go.sum
│   │
│   └── frontend/
│       ├── index.html
│       ├── style.css
│       ├── script.js
│       ├── auth.html
│       ├── auth.css
│       ├── auth.js
│       └── about.html
│
└── README.md
```

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

**2. Navigate to the backend folder**

```bash
cd backend
```

**3. Install dependencies**

```bash
go mod tidy
```

**4. Set the JWT secret**

Windows PowerShell:

```powershell
$env:JWT_SECRET="your_secret_key"
```

Linux/macOS:

```bash
export JWT_SECRET="your_secret_key"
```

**5. Run the application**

```bash
go run main.go
```

**6. Open in your browser**

```text
http://localhost:3000
```

## 🔄 How It Works

1. Enter a long URL in the input field.
2. The frontend sends the URL to the Go backend.
3. The backend generates a unique short identifier.
4. The original URL and short identifier are stored.
5. A shortened link is returned to the user.
6. Open the short link to get redirected to the original URL.

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/shorten` | Shorten a URL |
| GET | `/redirect/{id}` | Redirect to original URL |
| POST | `/register` | Register a user |
| POST | `/login` | User login |

## ☁️ Deployment

The application is deployed on **Render** and connected to GitHub for source code management.

**Live URL:** https://url-shortner1-0p08.onrender.com

## 🔒 Storage Information

Currently, the application uses in-memory maps to store user information and shortened URLs. Data may be lost when the server restarts or redeploys.

## 🚧 Future Improvements

- MongoDB integration for permanent storage.
- Custom short URL generation.
- URL analytics and click tracking.
- Link expiration functionality.
- Enhanced security and validation.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Go backend development.
- HTTP requests and API handling.
- JWT authentication.
- Password hashing using bcrypt.
- URL shortening and redirection.
- Frontend-backend integration.
- GitHub and Render deployment.

## 👨‍💻 Author

**Shortly - URL Shortener**

Developed as a mini project to explore backend and web application development.

---

⭐ If you like this project, consider giving it a star!

**Shortly | Making Long Links Shorter.** 🔗
