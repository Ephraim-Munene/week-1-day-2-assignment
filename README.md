# Simple Responsive Web Components

A collection of clean, responsive, and visually appealing web pages/components built with vanilla HTML and custom CSS. 

## 📁 Project Structure

*   **`business-card.html`**: A sleek digital business card for Ephraim Munene. It features interactive navigation links for social platforms, quick contact buttons, and elegant layout formatting.
*   **`pricing.html`**: A modern, responsive pricing grid showcasing three subscription tiers (Free, Pro, and Enterprise) structured with CSS Flexbox. It features a highlighted "Most Popular" card with a badge.
*   **`styles.css`**: The unified stylesheet shared across both components, utilizing modern CSS features, structured layout systems (Flexbox), customized typography, and curated color palettes.

---

## 🚀 Setup & Viewing Instructions

Since this project consists of standard vanilla HTML & CSS, there is no build step or installation required! You can run it locally in a couple of ways:

### Method 1: Local Development Server (Recommended)
Running a local development server ensures proper file/asset resolution and mirrors how pages behave in production.

*   **Option A: Using Python (Pre-installed on most systems)**
    1. Open your terminal (PowerShell, Command Prompt, or bash) in this project folder.
    2. Start a simple HTTP server:
       ```bash
       python -m http.server 8000
       ```
    3. Open your browser and navigate to `http://localhost:8000`.

*   **Option B: Using Node.js / `npx`**
    1. If you have Node.js installed, run:
       ```bash
       npx serve
       ```
    2. Open the URL provided in the terminal output (usually `http://localhost:3000` or `http://localhost:5000`).

*   **Option C: VS Code Live Server Extension**
    1. Open this folder in VS Code.
    2. Install the **Live Server** extension (by Ritwick Dey).
    3. Click the **"Go Live"** button in the status bar at the bottom right.

### Method 2: Direct File Viewing
For quick viewing without terminal setup:
1. Locate `business-card.html` or `pricing.html` in your file explorer.
2. Double-click either file to open it directly in your default web browser.

---

## 🎨 Key Features Implemented

*   **Fully Responsive**: Styled using modern CSS Flexbox and media queries to look gorgeous on desktop, tablet, and mobile screens.
*   **Visual Architecture**: Curated color palettes with rich contrasts, clean borders, modern dividers, and custom typography to establish visual hierarchy.
*   **Interactive Elements**: Hover transitions and states on card components, social links, and call-to-action buttons for an engaging user experience.
