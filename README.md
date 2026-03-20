Secure Multi-Tab Session Guard

📦 Version

2.0.0-beta.3

📖 Description

Secure Multi-Tab Session Guard is a lightweight utility for detecting
user inactivity (idle state) and managing session behavior across
multiple browser tabs.

It helps developers: - Detect user inactivity - Sync session state
across tabs - Handle auto logout scenarios - Improve application
security

[A Complete Guide to Prevent Duplicate Sessions Across Multiple Tabs in ReactJs.](https://www.sevensquaretech.com/prevent-duplicate-sessions-multiple-tabs-react/)
---

🚀 Features

- ⏱️ Idle detection based on user activity
- 🔄 Multi-tab session synchronization
- 🔐 Helps implement secure logout across tabs
- ⚡ Lightweight and fast
- 🧩 Easy integration with any React/Vite project

---

📁 Project Structure

    /dist        → Compiled build output

---

🛠️ Installation

    npm install secure-multi-tab-session-guard

---

⚙️ Usage

Basic Example

    import Idle from 'secure-multi-tab-session-guard';

    const idle = new Idle({
      timeout: 60000, // 1 minute
      onIdle: () => {
        console.log('User is idle');
      },
      onActive: () => {
        console.log('User is active');
      }
    });

    idle.start();

---

🔄 Multi-Tab Sync Example

    // Trigger logout in all tabs
    localStorage.setItem('logout', Date.now());

    // Listen for logout event
    window.addEventListener('storage', (event) => {
      if (event.key === 'logout') {
        window.location.href = '/login';
      }
    });

---

📜 Scripts

- npm run dev → Start development server
- npm run build → Build project
- npm run preview → Preview production build

---

🌐 Browser Support

- Modern browsers
- Not supported in Internet Explorer 11

---

📦 Build Outputs

- ES Module → dist/idle-js.es.js
- UMD Module → dist/idle-js.umd.js

---

🧠 Keywords

idle, events, interactivity, timeout, activity, user state
