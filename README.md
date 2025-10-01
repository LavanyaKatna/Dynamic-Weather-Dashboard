
# Real-Time Weather Dashboard

## Project Overview

The **Real-Time Weather Dashboard** is a web application that provides users with **current weather information** and a **5-day forecast** for any city or their current location. The dashboard is designed with a simple, user-friendly interface that displays key weather data such as temperature, humidity, wind speed, and weather conditions.

This project leverages the **OpenWeatherMap API** to fetch real-time weather data and dynamically updates the UI based on user input or geolocation.

---

## Features

* Fetch **current weather** using:

  * City name input
  * User's **current location** via geolocation
* Display **temperature**, **humidity**, **wind speed**, **weather description**, and **weather icon**
* Display a **5-day weather forecast** with icons and temperatures
* Responsive and mobile-friendly design using **Tailwind CSS**
* Animated loading and error handling for better user experience

---

## Technologies Used

* **Frontend:** HTML5, CSS3, JavaScript
* **Styling:** Tailwind CSS
* **Fonts:** Google Fonts – Inter
* **APIs:**
    * OpenWeatherMap API
            * Current Weather API – Fetch real-time weather by city or coordinates
            * 5-Day / 3-Hour Forecast API – Fetch forecast data for the next 5 days
  * [OpenWeatherMap Current Weather API](https://openweathermap.org/current)
  * [OpenWeatherMap 5-Day/3-Hour Forecast API](https://openweathermap.org/forecast5)

---


## Installation and Setup

1. **Clone the repository:**

```bash
git clone https://github.com/yourusername/weather-dashboard.git
cd weather-dashboard
```

2. **Open `index.js` and replace `API_KEY`** with your OpenWeatherMap API key:

```javascript
const API_KEY = 'YOUR_API_KEY';
```

3. **Open `index.html`** in your web browser to run the application locally.

---

## Usage

1. Enter a **city name** or type **"current location"** in the input field.
2. Click the **Get Weather** button or press **Enter**.
3. The dashboard will fetch and display:

   * Current weather for the selected city
   * 5-day forecast with temperatures and weather icons
4. If geolocation is allowed, the app can automatically fetch weather for your current location on page load.

---

## Notes

* The **5-day forecast** displays one weather reading per day (closest to noon) because the OpenWeatherMap 5-day forecast API provides data in **3-hour intervals**.
* If you want a **7-day forecast**, consider using the **OpenWeatherMap One Call API**.

---

## Error Handling

* If a city is not found, an error message is displayed:
  *“City not found. Please check the city name.”*
* If geolocation permission is denied, the user is prompted to enter a city manually.

---

## Future Enhancements

* Add **dynamic background images** based on weather conditions
* Upgrade to **7-day forecast** using One Call API
* Include additional data such as sunrise/sunset times, UV index, and air quality
* Dark/light mode toggle for better UI experience

---


## Author
LAVANYA KATNA


