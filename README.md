# SkyPulse - Interactive Weather Dashboard

[![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap-API-blue)](https://openweathermap.org/api)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## Overview

SkyPulse is a modern, single-page interactive weather dashboard built with vanilla HTML, CSS, and JavaScript. It offers real-time weather data, hourly and weekly forecasts, air quality index (AQI), and supports voice search — all in a sleek, responsive UI with light/dark themes and animated backgrounds.

---

## Features

- **Current weather** conditions for any city or your current location
- **7-day daily forecast** with highs and lows using Chart.js
- **12-hour hourly forecast** with temperature and precipitation charts
- **Air Quality Index (AQI)** data fetched from OpenWeatherMap
- **Voice search** support using Web Speech API for easy city lookup
- **Automatic and manual light/dark theme toggle**
- **Recent search history** saved in localStorage with clickable city chips
- **Popular city quick search chips**
- Animated weather backgrounds and icons (using CSS & Lottie)
- Fully responsive layout with glassmorphism effect


---

## Demo
![Screenshot](image.png)
---

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari)
- OpenWeatherMap API Key (free tier) — get it here: [OpenWeatherMap Signup](https://home.openweathermap.org/users/sign_up)

### Installation

1. Clone or download this repository.
2. Open the `index.html` file in your favorite code editor.
3. Replace the placeholder API key in the script:
   ```js
   const OWM_API_KEY = 'YOUR_OPENWEATHERMAP_API_KEY';
