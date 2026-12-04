# 🌤️ Weather Bot

A Python-based weather monitoring project that retrieves real-time weather information for Antalya and delivers updates through Telegram and desktop notifications.

The project explores API integration, web scraping, automated notifications, and Python-based automation.

## ✨ Features

- 🌡️ Real-time temperature updates
- 🌤️ Weather condition detection
- 💧 Humidity information
- 💨 Wind speed monitoring
- 📱 Telegram weather notifications
- 🖥️ Desktop notifications
- 🔄 Automatic weather monitoring
- 📍 Antalya-based weather tracking

## 🛠️ Technologies Used

- Python
- Requests
- BeautifulSoup
- Open-Meteo API
- Telegram Bot API
- Plyer

## ⚙️ Project Structure

```text
weather-bot/
│
├── .github/
│   └── workflows/
│
├── agent.py
├── main.py
├── requirements.txt
└── README.md
```

## 📥 Installation

### 1. Clone the repository

```bash
git clone https://github.com/rasullaziz/weather-bot.git
```

### 2. Navigate to the project directory

```bash
cd weather-bot
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

For desktop notifications, install Plyer:

```bash
pip install plyer
```

## 🚀 Running the Application

### Telegram Weather Bot

```bash
python agent.py
```

### Desktop Weather Notifications

```bash
python main.py
```

**Note:** Telegram credentials should be configured securely using environment variables. Never publish bot tokens or private credentials in your repository.

## 🌍 Weather Data

The project uses weather information from:

- Open-Meteo API
- Google Weather search results (desktop notification implementation)

## 🎯 Project Goals

- Practice Python programming.
- Learn API integration and HTTP requests.
- Explore web scraping with BeautifulSoup.
- Understand automated notification systems.
- Develop practical automation projects.

## 👨‍💻 Author

**Rasul Aziz**

Computer Engineering Student

[GitHub Profile](https://github.com/rasullaziz)

---

⭐ If you find this project interesting, feel free to give it a star!
