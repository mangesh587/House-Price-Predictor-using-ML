🏠 House Price Prediction using Machine Learning

<p align="center">
  <b>A Python-based property price estimation web application using Flask and housing dataset analysis.</b>
</p><p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Flask-Web%20Framework-black?logo=flask" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Status-Active-success" />
</p>---

📌 Project Overview

House Price Prediction using Machine Learning is a Python-based web application designed to help users explore residential property details and view their corresponding market prices and rental information.

The application uses a housing dataset containing property information such as location, building name, BHK configuration, carpet area, property price, and rental price.

Users can select a location, choose a building, select the required BHK configuration, and view the corresponding property details through an interactive web interface.

The project combines Python, Flask, Pandas, HTML, CSS, and JavaScript to demonstrate data handling and web application development.

🎯 Project Objectives

- Develop a web-based property price estimation application.
- Organize and retrieve residential property information.
- Provide location-based property selection.
- Display property details based on building and BHK configuration.
- Present market price and rental information.
- Explore the application of Python and Machine Learning technologies in real estate.

✨ Key Features

- Location Selection: Choose from available property locations.
- Building Selection: Dynamically retrieve buildings based on the selected location.
- BHK Selection: Display available property configurations.
- Automatic Area Display: Show the carpet area associated with the selected property.
- Property Price Display: View the recorded property market price.
- Rental Information: Check rental availability and rental price.
- Interactive Interface: Simple and responsive property selection interface.
- Flask Backend: Handle requests and retrieve property information from the dataset.

🛠️ Technologies Used

Technology| Purpose
Python| Backend programming
Flask| Web application framework
Pandas| Dataset loading and processing
HTML5| Web page structure
CSS3| Interface styling
JavaScript| Dynamic interactions
JSON| Backend and frontend data exchange
Scikit-learn| Machine learning library included in project dependencies

📂 Project Structure

House-Price-Predictor-using-ML/
│
├── templates/
│   └── index.html
│
├── House_Price_3tryer.csv
├── main.py
├── model.pkl
├── requirements.txt
└── README.md

File Description

- "main.py" – Flask application and backend routes.
- "index.html" – Frontend interface for selecting property details.
- "House_Price_3tryer.csv" – Housing dataset containing property information.
- "model.pkl" – Saved machine learning model artifact.
- "requirements.txt" – Python dependencies.
- "README.md" – Project documentation.

⚙️ Application Workflow

1. The Flask application loads the housing dataset using Pandas.
2. Available locations are displayed in the interface.
3. The user selects a location.
4. The application retrieves the corresponding building names.
5. The user selects a building and BHK configuration.
6. The associated carpet area and property details are retrieved.
7. The application displays the recorded property price and rental information.

🔄 Application Architecture

          User
            |
            v
     HTML/CSS Interface
            |
            v
       JavaScript
            |
            v
       Flask Backend
            |
            v
       Pandas Dataset
            |
            v
    Property Information
            |
            v
      Result Display

🚀 Installation and Setup

Follow these steps to run the project locally.

1. Clone the Repository

git clone https://github.com/mangesh587/House-Price-Predictor-using-ML.git

2. Navigate to the Project Directory

cd House-Price-Predictor-using-ML

3. Create a Virtual Environment

python -m venv venv

4. Activate the Virtual Environment

Windows:

venv\Scripts\activate

Linux / macOS:

source venv/bin/activate

5. Install Dependencies

pip install -r requirements.txt

6. Run the Application

python main.py

7. Open in Browser

Visit:

http://127.0.0.1:5000

📊 Dataset Information

The project uses a CSV dataset containing residential property information.

Feature| Description
Building_Name| Name of the residential building
Carpet_Area| Property carpet area
BHK| Number of bedrooms, hall and kitchen
Floor_Number| Property floor number
Location| Property location
Furnished| Furnishing information
Type| Property type
Bathrooms| Number of bathrooms
Parking| Parking availability
Lift| Lift availability
Railway_Station-KM| Distance from railway station
Price| Property market price
Available_for_Rent| Rental availability
Rented_Price| Rental price

🔮 Future Enhancements

- Integrate the trained machine learning model into the Flask prediction workflow.
- Add price predictions for properties not present in the dataset.
- Improve model evaluation using regression metrics such as MAE, RMSE and R².
- Add interactive charts and property price comparisons.
- Expand the dataset with additional locations and property details.
- Improve the user interface and mobile responsiveness.
- Deploy the application on a cloud platform.

⚠️ Implementation Note

The current Flask application retrieves property prices and rental details from the CSV dataset. Although a "model.pkl" file is included in the repository, the current "main.py" does not load it for prediction. Integrating the trained model into the application is a potential enhancement.

👨‍💻 Author

Mangesh Kanse

- GitHub: "@mangesh587" (https://github.com/mangesh587)
- LinkedIn: "Mangesh Kanse" (https://linkedin.com/in/mangesh1911)
- Portfolio: "Personal Portfolio" (https://mangesh587.github.io/Portfolio/)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p><p align="center">
  Made with Python and Flask by Mangesh Kanse
</p>
