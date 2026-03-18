# 🌦️ Weather Forecast & Prediction App

A full-stack weather application built with **Django** that combines live weather data from the OpenWeatherMap API with a **Machine Learning** model trained on historical weather data — giving you real-time conditions *and* intelligent short-term forecasts.

---

## 📸 Preview

> Search any city → get live weather, ML-powered rain prediction, and a 5-hour temperature & humidity forecast with interactive charts.

---

## ✨ Features

- 🔍 **City Search** — Look up current weather for any city worldwide
- 🌡️ **Live Weather Data** — Temperature, feels like, min/max, humidity, wind speed, pressure, visibility, cloud cover
- 🤖 **Rain Prediction** — Random Forest Classifier trained on historical data predicts whether it will rain
- 📈 **5-Hour Forecast** — ML regression models predict temperature and humidity for the next 5 hours
- 📊 **Interactive Chart** — Chart.js visualization of the forecast data
- 🎨 **Dynamic UI** — Background and theme change based on current weather conditions (clear, rain, snow, fog, thunder, etc.)

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, Django 5.1 |
| Machine Learning | scikit-learn (Random Forest Classifier + Regressor) |
| Data Processing | pandas, NumPy |
| Weather Data | OpenWeatherMap API |
| Frontend | HTML5, CSS3, Bootstrap Icons, Chart.js |
| Database | SQLite3 |

---

## 📁 Project Structure

```
weatherProject/
├── manage.py
├── weather.csv                  # Historical weather dataset for ML training
├── forecast/                    # Main Django app
│   ├── views.py                 # Core logic: API calls, ML training, predictions
│   ├── urls.py
│   ├── templates/
│   │   └── weather.html         # Main UI template
│   └── static/
│       ├── css/styles.css
│       ├── js/chartSetup.js     # Chart.js forecast chart
│       └── img/                 # Weather condition images
└── weatherProject/              # Django project settings
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```

---

## ⚙️ How It Works

### 1. Live Data
When a user searches for a city, the app fetches real-time weather from the **OpenWeatherMap API** — including temperature, humidity, wind direction/speed, pressure, and visibility.

### 2. Rain Prediction (Classification)
A **Random Forest Classifier** is trained on `weather.csv` using these features:

- Min/Max Temperature
- Wind Gust Direction & Speed
- Humidity
- Pressure
- Current Temperature

It then predicts whether it will rain based on the current city's live readings.

### 3. Temperature & Humidity Forecast (Regression)
Two **Random Forest Regressor** models learn sequential patterns from the historical dataset and predict the next 5 hourly values for temperature and humidity starting from the current reading.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- An [OpenWeatherMap API key](https://openweathermap.org/api) (free tier works)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YourUsername/weather-prediction.git
cd weather-prediction

# 2. Create and activate a virtual environment
python -m venv myenv
myenv\Scripts\activate        # Windows
# source myenv/bin/activate   # macOS/Linux

# 3. Install dependencies
pip install django requests pandas numpy scikit-learn pytz

# 4. Add your API key
# In forecast/views.py, replace:
API_KEY = 'your_openweathermap_api_key_here'

# 5. Update the CSV path
# In forecast/views.py, update this line to your local path:
csv_path = os.path.join('path/to/your/weather.csv')

# 6. Run the development server
python manage.py migrate
python manage.py runserver
```

Then open your browser at `http://127.0.0.1:8000/`

---

## 📊 Dataset

The `weather.csv` file contains historical weather records used to train the ML models. It includes columns like:

`MinTemp`, `MaxTemp`, `WindGustDir`, `WindGustSpeed`, `Humidity`, `Pressure`, `Temp`, `RainTomorrow`

---

## 🔮 Future Improvements

- [ ] Fix hardcoded CSV path to use a relative `os.path` or Django's `BASE_DIR`
- [ ] Cache trained models (pickle/joblib) to avoid retraining on every request
- [ ] Add a 7-day forecast view
- [ ] Deploy to a cloud platform (Render, Railway, or Heroku)
- [ ] Add unit tests

---

## 🙏 Acknowledgements

- [OpenWeatherMap API](https://openweathermap.org/) for live weather data
- [scikit-learn](https://scikit-learn.org/) for ML models
- [Chart.js](https://www.chartjs.org/) for forecast visualizations
- [Bootstrap Icons](https://icons.getbootstrap.com/) for UI icons

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
