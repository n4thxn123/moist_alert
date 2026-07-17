# MoistAlert 🌱💧

MoistAlert is an IoT-based soil moisture monitoring and alert system. It reads live sensor data from an Arduino and provides a real-time web dashboard to monitor the health and hydration of your plants. 

## Features
- **Real-Time Data Monitoring**: Reads serial data directly from connected soil moisture sensors (via Arduino).
- **Interactive Web Dashboard**: Beautifully designed UI to check soil status, weather, and previous irrigations (`home.html`, `moisture.html`, `weather.html`).
- **Automated Logging**: Logs moisture status to local JSON files (`moisture-status.json`).
- **Alerts & Notifications**: Keeps you updated when your plants need watering (`notify.html`, `status.html`).

## Project Structure
- `data_updater.py`: Python script that acts as a bridge between the Arduino (via serial port) and the web interface. It reads sensor values, calculates if the soil is "Wet" or "Dry", and updates the JSON data store.
- `*.html`: The frontend templates for the web application (Home, Moisture, Weather, OTP, and Status).
- `*.json`: Local data storage for irrigation history and live moisture status.

## How to Run

1. **Hardware Setup**:
   - Connect your Arduino with the soil moisture sensor to your computer.
   - Note the COM port (e.g., `COM3`, `COM5`).

2. **Data Updater (Backend)**:
   - Make sure you have Python installed.
   - Install the `pyserial` package:
     ```bash
     pip install pyserial
     ```
   - Update `data_updater.py` with your correct `PORT` and `BAUD_RATE`.
   - Run the script:
     ```bash
     python data_updater.py
     ```

3. **Web Interface (Frontend)**:
   - Simply open `index.html` or `home.html` in your favorite web browser to view the dashboard!

## Contributing
Feel free to submit pull requests or open issues if you'd like to add new features, fix bugs, or improve the UI!
