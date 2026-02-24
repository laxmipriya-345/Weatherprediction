Weather Prediction System (Java, API, JSON)
📌 Project Overview

The Weather Prediction System is a Java-based application that fetches real-time weather information for any location using a weather API. The system retrieves live weather data in JSON format, parses it using Java libraries, and displays key weather parameters in a clear and user-friendly interface.

This project demonstrates the integration of Java with REST APIs and JSON data processing to build a real-world application for weather monitoring and analysis.

🚀 Features

🌍 Search weather by city name or location

🌡️ Displays real-time temperature

💨 Shows wind speed and direction

☁️ Displays cloud coverage

🌬️ Atmospheric pressure information

🌅 Sunrise and sunset time

🌧️ Weather condition (Clear, Rainy, Cloudy, etc.)

🔄 Real-time data using Weather API

📊 JSON parsing using Java libraries

🛠️ Technologies Used

Programming Language: Java

API Integration: RESTful Weather API

Data Format: JSON

Libraries:

org.json / Gson (for JSON parsing)

Java HTTP Client / URLConnection

IDE: Eclipse / IntelliJ IDEA / NetBeans

🧩 System Architecture
User Input (City Name)
        ↓
Weather API Request
        ↓
JSON Response
        ↓
JSON Parsing using Java
        ↓
Display Weather Information
📂 Project Structure
WeatherPredictionSystem/
│
├── src/
│   ├── WeatherApp.java
│   ├── WeatherService.java
│   ├── JsonParser.java
│
├── lib/
│   └── json.jar
│
├── README.md
└── config.properties
⚙️ How It Works

User enters the city name.

Java application sends a request to the Weather API.

API returns weather data in JSON format.

Java parses JSON data using libraries.

Weather details are displayed to the user.

▶️ How to Run the Project
Step 1: Clone the repository
git clone https://github.com/your-username/weather-prediction-system.git
Step 2: Open in IDE

Open the project in Eclipse, IntelliJ IDEA, or NetBeans.

Step 3: Add JSON Library

Add required JSON library (org.json or Gson) to the project classpath.

Step 4: Add API Key

Get a free API key from a weather provider and add it in the code:

String apiKey = "YOUR_API_KEY";
Step 5: Run the application

Run the main Java file:

WeatherApp.java
📊 Example Output
City: Bhubaneswar
Temperature: 30°C
Weather: Cloudy
Wind Speed: 12 km/h
Pressure: 1012 hPa
Sunrise: 05:30 AM
Sunset: 06:15 PM
🎯 Learning Outcomes

Understanding REST API integration in Java

Working with JSON data

HTTP request and response handling

Real-world application development

Data parsing and display

🔮 Future Enhancements

GUI using Java Swing or JavaFX

5-day weather forecast

Location auto-detection

Save weather history

Weather alerts and notifications

👩‍💻 Author

Laxmipriya Rout
B.Tech CSE | AI & Data Science Enthusiast
