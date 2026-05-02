# WeatherWise – Real-Time Weather App

WeatherWise is a sleek, modern weather application that provides real-time weather data for any city worldwide. It features a beautiful glass-morphism user interface, unit toggling (°C/°F), geolocation support, and detailed weather metrics.

![WeatherWise Preview](https://via.placeholder.com/800x400?text=WeatherWise+App)

## ✨ Features

- **Real-time Weather Data** – Fetches current weather conditions using OpenWeatherMap API
- **Search by City** – Enter any city name to get instant weather information
- **Geolocation Support** – Automatically detect and show weather for your current location
- **Unit Toggle** – Switch between Celsius (°C) and Fahrenheit (°F) with one click
- **Detailed Metrics** – Displays temperature, feels like, humidity, wind speed & direction, pressure, visibility, sunrise/sunset times
- **Responsive Design** – Works seamlessly on desktop, tablet, and mobile devices
- **Glass-morphism UI** – Modern frosted glass effect with smooth animations
- **Dynamic Weather Icons** – Visual weather representation from OpenWeatherMap

## 🚀 Live Demo

You can try the app online at: [https://weatherwise-demo.netlify.app](https://weatherwise-demo.netlify.app)

## 📋 Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection
- OpenWeatherMap API key (free tier available)

## 🔧 Installation & Setup

### 1. Clone or Download the Project

```bash
git clone https://github.com/yourusername/weatherwise.git
Or simply download the index.html file to your local machine.

2. Get an OpenWeatherMap API Key
Go to OpenWeatherMap

Sign up for a free account

Navigate to the API Keys section

Copy your default API key or generate a new one

3. Configure the API Key
Open the index.html file in a text editor and locate line 164:

javascript
const API_KEY = 'bd5e378503939ddaee76f12ad7a97608';  // ← Replace with your own key
Replace the existing key with your personal OpenWeatherMap API key:

javascript
const API_KEY = 'your_actual_api_key_here';
4. Run the Application
Option A: Direct Browser

Double-click the index.html file to open it in your default web browser

Option B: Local Development Server (recommended for best experience)

bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using VS Code Live Server extension
# Right-click on index.html → Open with Live Server
Then open http://localhost:8000 in your browser.

📱 Usage Guide
Search for a City
Type a city name in the search box (e.g., "London", "Tokyo", "New York")

Click the search icon (🔍) or press Enter

Weather information will display instantly

Use Your Current Location
Click the location button (📍)

Allow browser permission when prompted

The app will fetch weather for your exact location

Switch Temperature Units
Click °C for Celsius

Click °F for Fahrenheit

All temperature-related values update automatically

📊 Weather Data Displayed
Metric	Description
Temperature	Current temperature in selected unit
Feels Like	Perceived temperature
Humidity	Relative humidity percentage
Wind Speed & Direction	Wind speed with cardinal direction
Pressure	Atmospheric pressure (hPa)
Visibility	Visibility distance in kilometers
Sunrise/Sunset	Local sunrise and sunset times
Weather Description	Text description (e.g., "clear sky", "light rain")
🛠️ Technology Stack
HTML5 – Semantic structure

CSS3 – Glass-morphism effects, animations, responsive design

JavaScript (ES6+) – Async/await, Fetch API, DOM manipulation

Font Awesome 6 – Icon library for visual elements

OpenWeatherMap API – Weather data provider

📁 Project Structure
text
weatherwise/
│
├── index.html          # Main application file (HTML, CSS, JS)
└── README.md           # Project documentation
⚙️ API Reference
The app uses the OpenWeatherMap Current Weather Data API endpoint:

text
https://api.openweathermap.org/data/2.5/weather
Parameters:

q – City name (e.g., "London")

lat / lon – Geographic coordinates

appid – Your API key

units – metric (Celsius) or imperial (Fahrenheit)

Response includes: temperature, feels like, humidity, wind, pressure, visibility, weather conditions, sunrise/sunset times, and more.

🔒 Privacy Note
Location data is only used to fetch weather information and is never stored or transmitted elsewhere

No personal data is collected or saved by this application

The app works entirely client-side; no backend server involvement

🐛 Troubleshooting
"City not found" Error
Ensure the city name is spelled correctly

Try adding the country code (e.g., "Paris, FR")

Check if the city exists in OpenWeatherMap's database

"API key invalid" Error
Verify your API key is correctly copied

Make sure your OpenWeatherMap account is active

New API keys can take up to 2 hours to activate

Geolocation Not Working
Ensure you've granted location permission to the website

Check if your browser supports Geolocation API

Try searching for a city manually as a fallback

Weather Data Not Loading
Check your internet connection

Open browser console (F12) for detailed error messages

Verify your API key hasn't exceeded the free tier limit (60 calls/minute)

📝 License
This project is open-source and available under the MIT License. You are free to use, modify, and distribute it for personal or commercial purposes.

🙏 Acknowledgements
Weather data provided by OpenWeatherMap

Icons by Font Awesome

Inspiration from modern weather app designs

📞 Support
For issues, questions, or contributions:

Open an issue on GitHub

Contact: your-email@example.com

Enjoy checking the weather with WeatherWise! ☀️🌧️⛈️
