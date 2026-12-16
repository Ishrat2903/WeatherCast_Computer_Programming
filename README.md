# WeatherCast – Python Weather Application

WeatherCast is a Python-based weather application that allows users to search for different cities and view current weather information, a 7-day forecast and hourly temperature changes for the current day.

The application uses the Open-Meteo API to retrieve weather data and Tkinter to provide a simple graphical user interface.

## Features

- **City Search:** Search for a city and retrieve its weather information.
- **Current Weather:** View temperature, humidity, wind speed and weather conditions.
- **7-Day Forecast:** Check daily weather conditions with minimum and maximum temperatures.
- **Hourly Temperature Chart:** View the remaining hourly temperature forecast for the current day through a line chart.
- **Favourite Cities:** Save favourite cities and select them from a dropdown menu.
- **Error Handling:** Display appropriate messages for invalid city searches, API errors and file-related issues.

## Technologies Used

- **Python** – Main programming language.
- **Tkinter** – Graphical user interface.
- **Open-Meteo API** – Weather and geocoding data.
- **Requests** – Sending HTTP requests to the API.
- **JSON** – Saving and loading favourite cities.
- **Jupyter Notebook** – Development environment.

## Project Structure

```text
WeatherCast/
│
├── WeatherCast_Python_Project.ipynb
├── LICENSE
└── README.md
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone [https://github.com/Ishrat2903/WeatherCast_Computer_Programming/tree/main]
```

**2. Navigate to the project folder**

```bash
cd WeatherCast
```

**3. Install the required library**

```bash
pip install requests
pip install os
pip install json
pip install datetime
pip install tkinter
```

Tkinter and the other libraries used are included with standard Python installations in typical setups.

**4. Open the Jupyter Notebook**

```bash
jupyter notebook
```

Open `WeatherCast_Python_Project.ipynb` and run the notebook cells in order.

## API Used

WeatherCast uses the free [Open-Meteo API](https://open-meteo.com/) to retrieve weather information.

Two API services are used:

- **Geocoding API:** Searches for the entered city and retrieves its geographical coordinates.
- **Forecast API:** Uses the coordinates to retrieve current weather, hourly temperatures and the 7-day forecast.

## Future Improvements

- Improve the graphical user interface with weather icons.
- Extend hourly forecasts to additional days.
- Add an option to save previously retrieved weather information.
- Improve offline access to previously saved weather data.

## Author

**Ishrat Shaikh**

Developed as a Python programming project.

## 📄 License

This project is available under the MIT License. See the `LICENSE` file for details.
