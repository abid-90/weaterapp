# Weather Web App

A simple and elegant weather web application that allows users to check the current weather conditions for any city or their current location. The app features a modern glassmorphism design with interactive tilt effects.

## Features

- **City Search**: Enter any city name to get real-time weather information.
- **Geolocation Support**: Automatically fetch weather for your current location.
- **Weather Details**: Displays temperature, humidity, wind speed, and weather description.
- **Dynamic Backgrounds**: Background images change based on the searched city.
- **Responsive Design**: Works seamlessly on desktop and mobile devices.
- **Interactive UI**: Glassmorphism card with tilt effects for an engaging user experience.

## Technologies Used

- **HTML5**: Structure of the web app.
- **CSS3**: Styling with glassmorphism effects and responsive design.
- **JavaScript**: Fetching data from APIs and handling user interactions.
- **OpenWeatherMap API**: For retrieving weather data.
- **OpenCageData API**: For geocoding and reverse geocoding.
- **Vanilla Tilt.js**: For adding tilt effects to the weather card.

## Setup Instructions

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-username/weather-app.git
   cd weather-app
   ```

2. **Open in Browser**:
   - Open `index.html` in your preferred web browser.
   - No additional setup required as it's a static web app.

## Usage

1. **Search by City**: Type a city name in the search bar and press Enter or click the search button.
2. **Current Location**: Allow location access when prompted to get weather for your current position.
3. **View Details**: The app will display the weather information including temperature, humidity, wind speed, and description.

## API Keys

This app uses free API keys from OpenWeatherMap and OpenCageData. The keys are already included in the code for demonstration purposes. For production use, obtain your own keys:

- [OpenWeatherMap API](https://openweathermap.org/api)
- [OpenCageData API](https://opencagedata.com/)

Replace the API keys in `src/script.js`:
```javascript
let weather = {
  apiKey: "your-openweathermap-api-key",
  // ...
};

let geocode = {
  reverseGeocode: function (latitude, longitude) {
    var apikey = "your-opencagedata-api-key";
    // ...
  }
};
```

## Screenshots

![Weather App Screenshot](./images/Screenshot%202021-08-29%20at%208.15.21%20PM-min.png)

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

Made with ❤️ by [Your Name]
