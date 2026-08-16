# LanceScheme — Modern Trading Bot Builder

![LanceScheme Dashboard](https://img.shields.io/badge/Status-Active-00F5A0?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Deriv API](https://img.shields.io/badge/API-Deriv%20v2.0-00E5FF?style=for-the-badge)

LanceScheme is a high-performance web dashboard for building, configuring, and executing automated trading strategies on Deriv synthetic indices and financial markets. It features a modern, dark cyber-terminal aesthetic inspired by modern algorithmic trading platforms.

---

## 🌟 Key Features

* **Cyber Trading Theme:** High-contrast dark mode canvas (`#0b0e14`) with glassmorphism overlays and glowing status metrics.
* **Live KPI Analytics:** Real-time metrics grid tracking Total Profit/Loss, Win Rate, Executed Trade Count, and Current Drawdown.
* **Flexible Strategy Builder:** Pre-configured strategy modes for **Rise / Fall**, **Matches / Differs**, and **Digit Differ** with customizable Martingale risk parameters.
* **Real-time Trade History:** Monospace execution table with live P/L color badges and order tracking.
* **Multi-Account Support:** Built-in account context switching between Demo ($10,000 balance) and Real Deriv trading accounts.
* **Fast WebSocket Latency:** Sub-10ms connection health status indicators for live tick execution.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, Modern CSS3 (CSS Variables, Flexbox, CSS Grid)
* **Icons & Fonts:** FontAwesome 6, Plus Jakarta Sans, JetBrains Mono
* **API Integration:** Deriv WebSocket API (`wss://ws.derivws.com/websockets/v3`)
* **Hosting / CI/CD:** Netlify + GitHub Continuous Deployment

---

## 🚀 Quick Start Guide

### Option 1: Live Web App
Access the deployed application directly at:
👉 **[lancescheme.netlify.app](https://lancescheme.netlify.app/#bot_builder)**

### Option 2: Local Development Setup

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/kadesarispah-crypto/lancescheme-com.git](https://github.com/kadesarispah-crypto/lancescheme-com.git)
   cd lancescheme-com
