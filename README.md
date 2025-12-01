# Play Store App Review Analysis EDA

## Project Overview
This project performs an Exploratory Data Analysis (EDA) on the Google Play Store apps and user reviews datasets. The goal is to discover key factors responsible for app engagement and success, helping developers and businesses make informed decisions.

## Problem Statement
App creators often lack clear insights into what drives installs, high ratings, and user engagement. Through EDA of Play Store data and reviews, we aim to identify key success factors to help developers make smarter decisions on app design, pricing, and strategy.

## Business Objective
To analyze Play Store app data and user reviews to uncover the key factors influencing app success—such as installs, ratings, pricing, and sentiment—so that app developers and businesses can make informed, data-driven decisions to improve app quality, user engagement, and market performance.

## Dataset
The analysis uses two datasets:
1.  **Play Store Data.csv**: Contains details about applications on the Google Play Store.
    *   Features: App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Ver, Android Ver.
2.  **User Reviews.csv**: Contains user reviews for the applications.
    *   Features: App, Translated_Review, Sentiment, Sentiment_Polarity, Sentiment_Subjectivity.

## Tools and Libraries Used
*   **Python**: The primary programming language for analysis.
*   **Pandas**: For data manipulation and analysis.
*   **NumPy**: For numerical computations.
*   **Matplotlib & Seaborn**: For static data visualization.
*   **Plotly**: For interactive visualizations.

## Project Structure
*   `Play_Store_App_Review_Analysis_EDA.ipynb`: The Jupyter Notebook containing the complete analysis, code, and visualizations.
*   `Play Store Data.csv`: Dataset containing app information.
*   `User Reviews.csv`: Dataset containing user reviews.
*   `README.md`: Project documentation.

## Key Analysis Steps
1.  **Data Loading**: Importing datasets and libraries.
2.  **Data Cleaning**: Handling missing values, correcting data types, and removing duplicates.
3.  **Exploratory Data Analysis (EDA)**:
    *   **Univariate Analysis**: Analyzing individual variables (e.g., distribution of ratings, categories).
    *   **Bivariate Analysis**: Exploring relationships between two variables (e.g., Rating vs. Installs, Price vs. Category).
    *   **Sentiment Analysis**: Analyzing user reviews to understand sentiment polarity and subjectivity.
4.  **Visualization**: Creating charts to visualize insights.

## How to Run
1.  Clone the repository.
2.  Ensure you have the required libraries installed (`pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`).
3.  Open `Play_Store_App_Review_Analysis_EDA.ipynb` in Jupyter Notebook or Google Colab.
4.  Run the cells to execute the analysis.

## Author
*   **Individual Contribution**
