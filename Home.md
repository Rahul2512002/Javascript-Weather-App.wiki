# Overview
The Weather App is a web-based application designed to provide users with real-time weather information based on their input. By leveraging the OpenWeatherMap API, users can easily fetch weather details, such as temperature, weather conditions, humidity, and wind speed, for any city or location. The app features a clean and intuitive interface, responsive design, and handles user input and errors gracefully.
# Table of Contents
1. [Getting Started](https://github.com/Rahul2512002/Javascript-Weather-App/wiki/_new#getting-started)
2. [Features](https://github.com/Rahul2512002/Javascript-Weather-App/wiki/_new#features)
3. [Technologies Used](https://github.com/Rahul2512002/Javascript-Weather-App/wiki/_new#technologies-used)
4. [API Integration](https://github.com/Rahul2512002/Javascript-Weather-App/wiki/_new#api-integration)
5. [Usage](https://github.com/Rahul2512002/Javascript-Weather-App/wiki/_new#usage)
6. [Error Handling](https://github.com/Rahul2512002/Javascript-Weather-App/wiki/_new#error-handling)
7. [Future Enhancements](https://github.com/Rahul2512002/Javascript-Weather-App/wiki/_new#future-enhancements)
8. [Contributing](https://github.com/Rahul2512002/Javascript-Weather-App/wiki/_new#contributing)
9. [License](https://github.com/Rahul2512002/Javascript-Weather-App/wiki/_new#license)
# Getting Started
## Prerequisites
* API Key: To use the Weather App, you need an API key from OpenWeatherMap. Sign up for a free API key.
## Installation
1. Clone the Repository:

git clone https://github.com/Rahul2512002/Javascript-Weather-App.git

2. Navigate to the Project Directory:

cd weather-app

3. Add your OpenWeatherMap API Key: Open the script.js file and replace 'YOUR_API_KEY' with your actual API key:

const apiKey = 'YOUR_API_KEY';

4. Run the App: Open the index.html file in your browser to start using the Weather App.
# Features
1. Real-Time Weather Data: Fetch and display current weather details including temperature, weather conditions, humidity, and wind speed.
2. User-Friendly Interface: A simple, clean interface that allows users to input a city and view weather data with ease.
3. Responsive Design: The app is optimized for both mobile and desktop devices, ensuring a smooth user experience across various screen sizes.
4. Error Handling: Provides feedback for invalid inputs and gracefully handles API errors.
# Technologies Used
* HTML: Provides the structure of the web app.
* CSS: Styles the app with responsive design principles.
* JavaScript: Powers the app's functionality, including API integration and data handling.
* OpenWeatherMap API: Supplies real-time weather data for the app.
# API Integration
The Weather App integrates with the OpenWeatherMap API to fetch weather data for any location specified by the user. The API provides various weather details such as temperature, weather conditions, humidity, and wind speed in a structured JSON format.
## Steps for API Integration:
1. Obtain API Key: Sign up on OpenWeatherMap and generate an API key.
2. Fetch Weather Data: Use the following endpoint to fetch weather data by city name:

https://api.openweathermap.org/data/2.5/weather?q={cityname}&appid={APIkey}&units=metric

3. Display Weather Data: Parse the JSON response and extract relevant details to display in the app.

# Usage
1. Enter City Name: Type the name of the city you want to check the weather for in the input field.
2. Click "Get Weather": Once you click the button, the app will fetch and display the weather information.
3. View Results: The app will show the temperature, weather condition, humidity, and wind speed for the specified location.
# Error Handling
The Weather App includes error handling mechanisms to ensure a smooth user experience:
* Invalid City Names: If the user inputs an invalid city name or a city that does not exist, the app will display an error message and prompt the user to enter a valid city name.
* API Errors: If the API request fails (e.g., due to network issues or an invalid API key), the app will notify the user and provide instructions for troubleshooting.
# Future Enhancements
Here are some potential enhancements for the Weather App:
1. Geolocation: Automatically detect the user’s location and display weather data without manual input.
2. 5-Day Forecast: Add a feature to show a 5-day weather forecast for the selected city.
3. Temperature Unit Conversion: Allow users to toggle between Celsius and Fahrenheit for temperature display.
4. Saved Locations: Enable users to save their favorite cities for quick access to weather information.
5. Historical Weather Data: Include historical weather data for the past few days.
# Contributing
If you would like to contribute to the Weather App, follow these steps:
1. Fork the repository.
2. Create a new branch (git checkout -b feature-branch).
3. Commit your changes (git commit -m 'Add new feature').
4. Push to the branch (git push origin feature-branch).
5. Create a pull request.
# License
This project is licensed under the MIT License. See the LICENSE file for more details.
# Acknowledgements
* [OpenWeatherMap](https://openweathermap.org/) for providing the weather data API.
* Icons from [FontAwesome](https://fontawesome.com/).
* [GitHub Pages](https://pages.github.com/) for hosting the demo.

