# Network Speed Test

A modern browser-based internet speed testing application built using pure HTML, CSS, and JavaScript.

This project measures real network download speed by downloading real files from online servers and calculating the transfer rate in Mbps (Megabits per second).

---

# Features

* Real internet speed testing
* Downloads actual files from servers
* Clean modern responsive UI
* Live progress bar animation
* Speed color indicators
* Error handling with fallback servers
* No installation required
* Fully client-side application
* Beginner friendly single-file project

---

# Technologies Used

* HTML5
* CSS3
* Vanilla JavaScript

---

# How It Works

The application:

1. Connects to online test servers
2. Downloads a test file
3. Measures download time
4. Calculates internet speed using:

Speed (Mbps) = (Downloaded Bytes × 8) ÷ Time in Milliseconds ÷ 1000

5. Displays the final result with visual indicators

---

# Speed Categories

| Speed Range   | Status |
| ------------- | ------ |
| Below 10 Mbps | Slow   |
| 10 – 50 Mbps  | Medium |
| Above 50 Mbps | Fast   |

---

# Project Structure

```text
project-folder/
│
└── index.html
```

Everything is contained inside a single HTML file.

---

# How To Run

## Method 1 — Direct Open

1. Save the file as:

```text
index.html
```

2. Double-click the file

OR

3. Open it in any browser:

   * Chrome
   * Edge
   * Firefox
   * Opera

---

## Method 2 — VS Code Live Server

1. Open folder in VS Code
2. Install "Live Server" extension
3. Right click `index.html`
4. Click:

```text
Open with Live Server
```

---

# Requirements

* Modern web browser
* Active internet connection

---

# Test Sources Used

The application attempts multiple download sources for reliability:

* Cloudflare Speed Test
* Google Static Files
* HTTPBin Random Bytes

If one source fails, the application automatically tries another.

---

# UI Components

* Start Test Button
* Animated Progress Bar
* Live Status Text
* Download Speed Display
* Downloaded File Size
* Test Duration
* Error Message Section

---

# Error Handling

The application handles:

* Failed servers
* No internet connection
* Blocked downloads
* HTTP errors
* Timeout failures

---

# Customization

You can easily modify:

## Background Colors

Inside CSS:

```css
background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
```

---

## Speed Thresholds

Inside JavaScript:

```javascript
if (speedMbps < 10)
```

```javascript
else if (speedMbps < 50)
```

---

## Button Styling

Modify:

```css
button {
    background: #3498db;
}
```

---

# Educational Value

This project helps beginners learn:

* Async JavaScript
* Fetch API
* DOM Manipulation
* CSS Animations
* Network Requests
* Performance Measurement
* Error Handling
* Responsive Design

---

# Advantages

* Lightweight
* No frameworks
* No backend required
* Easy to understand
* Easy to modify
* Portable single-file project

---

# Limitations

* Browser restrictions may affect accuracy
* Results depend on server response time
* Cannot fully match professional ISP speed tests
* Upload speed testing is not included

---

# Future Improvements

Possible upgrades:

* Upload speed testing
* Ping measurement
* Download history
* Charts and graphs
* Dark/light themes
* Mobile app version
* Multi-thread download testing

---

# License

Free to use for educational and personal projects.

---

# Author

Created using HTML, CSS, and JavaScript.
