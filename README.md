## Hi there 👋
Hi there,I'm Kaviyajothi

 B.E. Computer Science and Engineering Student
Aspiring Software Developer | Python Enthusiast

Welcome to my GitHub profile! I'm a Computer Science student passionate about programming, technology, software development, and data analysis.

 About Me
 Pursuing B.E. in Computer Science and Engineering.
 Currently learning and improving my programming skills.
 Interested in software development and web technologies.
 Love teamwork and learning new concepts.
Looking for internship opportunities to gain practical experience.
 Believe in continuous learning and building practical projects.
Technical Skills
Programming: Python
Database: MySQL
Web Technologies: HTML, CSS
Tools: Git, GitHub
Soft Skills: Teamwork, Communication, Self-Learning, Problem Solving
 Currently Learning
Improving Python programming skills.
Practicing SQL and database concepts.
Exploring web development.
Learning data analysis and visualization.
Building practical coding projects.
 My Projects
 1. Weather App Using Python
 Project Overview

A simple Python-based Weather Application that allows users to check real-time weather information for any city by entering its name.

Features
Search weather information by city name.
Display current temperature.
Show weather conditions.
Display humidity and wind speed.
Handle invalid city names and API errors.
 Technologies Used
Python
Requests Library
OpenWeatherMap API
JSON
Source Code

Create a file named weather.py.

python
import requests

API_KEY = "YOUR_API_KEY"

city = input("Enter city name: ")

url = (
    "https://api.openweathermap.org/data/2.5/weather"
    f"?q={city}&appid={API_KEY}&units=metric"
)

try:
    response = requests.get(url, timeout=10)
    data = response.json()

    if response.status_code == 200:
        print("\n----- WEATHER REPORT -----")
        print("City:", data["name"])
        print("Temperature:", data["main"]["temp"], "°C")
        print("Weather:", data["weather"][0]["description"])
        print("Humidity:", data["main"]["humidity"], "%")
        print("Wind Speed:", data["wind"]["speed"], "m/s")
        print("--------------------------")

    else:
        print("Error:", data.get("message", "Unable to fetch weather"))

except requests.exceptions.RequestException:
    print("Network error. Please try again.")

 How to Run
Install Python.
Install the required library:

pip install requests

Get an API key from OpenWeatherMap.
Configure your API key securely using an environment variable.
Run the application:

python weather.py

 Learning Outcomes
Understanding API integration using Python.
Working with JSON data.
Handling user input and exceptions.
Retrieving real-time information from external APIs.

Project Status: Learning Project

 2. Spotify Data Analysis Using Python
 Project Overview

A Python-based data analysis project that explores Spotify music data to discover patterns and trends in songs, artists, and music features.

The project uses data analysis and visualization techniques to understand music trends and generate insights from Spotify datasets.

Features
Analyze popular songs and artists.
Identify the top 10 popular tracks.
Explore song popularity.
Analyze danceability and energy.
Create visualizations using charts and graphs.
 Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Jupyter Notebook
 Source Code

Create a file named spotify_analysis.py.

python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load Spotify dataset
df = pd.read_csv("spotify.csv")

# Display first five records
print("\n----- SPOTIFY DATA -----")
print(df.head())

# Dataset information
print("\nDataset Information:")
df.info()

# Check missing values
print("\nMissing Values:")
print(df.isnull().sum())

# Display top 10 popular songs
if "track_name" in df.columns and "popularity" in df.columns:

    top_songs = df.sort_values(
        by="popularity",
        ascending=False
    ).head(10)

    print("\nTop 10 Popular Songs:")
    print(top_songs[["track_name", "popularity"]])

    plt.figure(figsize=(10, 6))

    sns.barplot(
        data=top_songs,
        x="popularity",
        y="track_name",
        hue="track_name",
        palette="viridis",
        legend=False
    )

    plt.title("Top 10 Popular Spotify Songs")
    plt.xlabel("Popularity")
    plt.ylabel("Track Name")
    plt.tight_layout()
    plt.show()

# Analyze danceability and energy
features = ["danceability", "energy"]

if all(col in df.columns for col in features):

    print("\nAverage Music Features:")
    print(df[features].mean())

    df[features].mean().plot(
        kind="bar",
        color=["green", "purple"]
    )

    plt.title("Average Danceability and Energy")
    plt.ylabel("Average Value")
    plt.tight_layout()
    plt.show()

print("\nAnalysis Completed!")

 How to Run
Install Python.
Install the required libraries:

pip install pandas numpy matplotlib seaborn

Download a Spotify music dataset in CSV format.
Rename the dataset to spotify.csv.
Place the CSV file in the same folder as the Python program.
Run the program:

python spotify_analysis.py

Required Dataset Columns:

track_name
popularity
danceability
energy
Learning Outcomes
Data analysis using Python.
Data cleaning and manipulation using Pandas.
Creating charts and visualizations.
Identifying trends and patterns in datasets.
Improving analytical and problem-solving skills.

Project Status: Learning / Academic Data Analysis Project

 Future Goals
Develop more Python projects.
Improve programming and analytical skills.
Explore advanced Python concepts.
Learn new technologies and frameworks.
Gain practical industry experience through internships.
 Connect With Me
LinkedIn: My LinkedIn Profile
GitHub: My GitHub Profile

 Thank you for visiting my profile!

Keep Learning | Keep Building | Keep Growing
