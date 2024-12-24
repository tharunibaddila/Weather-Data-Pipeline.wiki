1. Project Overview
Weather Data Pipeline is a data engineering project that collects weather data for a list of cities from the OpenWeatherMap API, processes the data (converting temperatures and wind speed), and loads it into an MSSQL database for further analysis. The project demonstrates how to automate data collection, transformation, and storage in a data pipeline.

2. Technologies Used
Python: The main programming language used for data collection, transformation, and loading.
OpenWeatherMap API: A third-party API used to fetch weather data for different cities.
MSSQL: Microsoft SQL Server used as the database to store the weather data.
pyodbc: A Python library used to connect to MSSQL for data insertion.
pandas: A Python library used for data manipulation and transformation.
logging: Python's logging module for error and status tracking.
3. Setup Instructions
Prerequisites:
Python 3.6 or higher
Required Python packages:
requests
pyodbc
pandas
You can install the required packages using:

bash
Copy code
pip install requests pyodbc pandas
Setting Up the MSSQL Database:
Ensure you have an MSSQL Server running.
Create a database named weather (or any other name you prefer).
Create a table WeatherData with the following schema:
sql
Copy code
CREATE TABLE WeatherData (
    City NVARCHAR(100),
    Country NVARCHAR(50),
    Latitude FLOAT,
    Longitude FLOAT,
    TempCelsius FLOAT,
    TempFahrenheit FLOAT,
    Humidity INT,
    WindSpeedKph FLOAT,
    RecordedAt DATETIME
);
API Key Setup:
Sign up for an API key at OpenWeatherMap.
Replace api_key = "YOUR_API_KEY" in the script with your actual API key.
4. How the Pipeline Works
1. Data Collection:
The script fetches weather data for a predefined list of cities using the OpenWeatherMap API.
Each city's weather data is collected using the get_weather_data function.
2. Data Transformation:
The fetched data is transformed:
Temperature is converted from Kelvin to Celsius and Fahrenheit.
Wind speed is converted from meters per second to kilometers per hour.
A timestamp is added for when the data is recorded.
3. Data Loading:
The transformed data is loaded into an MSSQL database using the load_to_mssql function.
The WeatherData table in MSSQL is populated with the city, country, latitude, longitude, temperature, humidity, wind speed, and the recorded timestamp.
5. Logging and Error Handling
The script uses Python's logging module to track the success or failure of each operation.
Any issues with the API request or database insertion are logged to weather_data_log.log.
6. Running the Script
To run the pipeline, simply execute the Python script:
bash
Copy code
python weather_data_pipeline.py
This will fetch weather data, process it, and load it into your MSSQL database.
7. Scheduling the Script
You can schedule the script to run at regular intervals using cron (Linux) or Task Scheduler (Windows) for periodic updates to the weather data in the database.