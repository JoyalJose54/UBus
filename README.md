# 🚌 UBus – Your Route, Your Time

![Project Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-ISC-blue)

**UBus** is a smart, real-time ticket booking and tracking system designed for **short-distance government buses**. Inspired by the simplicity of popular transit apps, UBus bridges the gap between public transport and modern technology, offering seamless digital ticketing and live GPS tracking for daily commuters.

---

## 🚀 Project Overview

In many regions, public transportation suffers from a lack of real-time information and convenient ticketing options. **UBus** solves this by providing a unified platform where users can:
- **Book digital tickets** instantly using their smartphones.
- **Track buses in real-time** with accurate GPS location.
- **View ETAs** for upcoming stops.
- **Go paperless** with secure digital passes.

## ✨ Key Features

- **📍 Live GPS Tracking**: Know exactly where your bus is and when it will arrive.
- **🎫 Digital Ticketing**: Book general tickets online and travel paper-free.
- **🔍 Smart Route Search**: Easily find buses operating on your specific route.
- **💳 Secure Payments**: Integrated digital payment options (UPI, Cards, Wallets).
- **📱 Responsive Web App**: Accessible on any device with a browser.

## 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| **Frontend** | HTML5, CSS3, JavaScript |
| **Backend** | Firebase Cloud Functions, Node.js |
| **Database** | Firebase Firestore (NoSQL, Real-time) |
| **Authentication** | Firebase Auth (Phone/OTP) |
| **Hosting** | Firebase Hosting |
| **Maps API** | Google Maps Platform |

## 🧩 Modules

### 1. User Interface (Web App)
The primary interface for commuters to search routes, book tickets, and track buses on a map.

### 2. GPS Data Uploader
A module designed for the bus driver or an onboard device to broadcast real-time coordinates to the server.

### 3. Admin Dashboard
A control panel for depot managers to monitor active buses, view ticket sales, and manage routes/schedules.

## 📦 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) installed on your machine.
- [Firebase CLI](https://firebase.google.com/docs/cli) installed globally (`npm install -g firebase-tools`).

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/JoyalJose54/UBus.git
    cd UBus
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Run Locally**
    Since this project uses Firebase Hosting, you can serve it locally:
    ```bash
    firebase emulators:start
    # OR for static files
    # Open public/index.html in your browser (some features may need a server)
    ```

## 🤝 Team

Developed as part of a 2-week **CREUD** internship project.

- **Team Members**: 4
- **Focus**: Web Development & Real-time Systems

---

*Made with ❤️ for better public transport.*
