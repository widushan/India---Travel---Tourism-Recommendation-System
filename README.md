# 🗺️ India Travel & Tourism Recommendation System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Flask](https://img.shields.io/badge/Flask-2.x-green?style=for-the-badge&logo=flask)
![Machine Learning](https://img.shields.io/badge/ML-Scikit--Learn-orange?style=for-the-badge&logo=scikit-learn)

**Discover your perfect Indian destination with AI-powered recommendations** ✨

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Technologies](#-technologies)

</div>

---

## 📖 About

An intelligent travel recommendation system that helps users discover the best destinations across India based on their preferences, travel history, and collaborative filtering. The system uses machine learning to predict destination popularity and provides personalized recommendations.

## ✨ Features

- 🎯 **Personalized Recommendations** - Get destination suggestions tailored to your preferences
- 🤝 **Collaborative Filtering** - Discover places loved by users with similar tastes
- 📊 **Popularity Prediction** - ML-powered predictions for destination popularity
- 🗺️ **State-wise Filtering** - Explore destinations by Indian states
- ⏰ **Best Time to Visit** - Get recommendations based on optimal travel seasons
- 👨‍👩‍👧‍👦 **Family-Friendly Options** - Filter by number of adults and children

## 🚀 Installation

### Prerequisites

- Python 3.7 or higher
- pip (Python package manager)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <your-git-repo-url>
   cd India---Travel---Tourism-Recommendation-System
   ```

2. **Install required packages**
   ```bash
   pip install flask pandas scikit-learn numpy
   ```

3. **Ensure data files are in place**
   - Make sure the `Data/` folder contains all required CSV files
   - Verify `model.pkl` and `label_encoders.pkl` are in the root directory

4. **Run the application**
   ```bash
   python app.py
   ```

5. **Access the application**
   - Open your browser and navigate to `http://localhost:5000`


   ## Screenshots

    <img width="1915" height="1023" alt="Image" src="https://github.com/user-attachments/assets/330431f6-a98e-4251-a592-25b897fc7748" />

    <img width="1908" height="1019" alt="Image" src="https://github.com/user-attachments/assets/706e40a2-c4e7-4d34-846a-758bc9ac5f16" />

    <img width="1906" height="1027" alt="Image" src="https://github.com/user-attachments/assets/66bec691-dfec-45ec-9136-3f1904e371bc" />

    <img width="1904" height="1025" alt="Image" src="https://github.com/user-attachments/assets/287d1c96-406a-431a-867f-c7131a85ab01" />


## 💻 Usage

1. **Start the Flask server** by running `python app.py`
2. **Fill in the recommendation form** with:
   - Your name and user ID
   - Destination preferences (Type, State, Best Time to Visit)
   - Travel details (Number of adults/children, Gender)
3. **Get personalized recommendations** based on your inputs and similar users' preferences
4. **Explore recommended destinations** with details like popularity, state, and best visiting times

## 🛠️ Technologies

- **Backend**: Flask (Python web framework)
- **Machine Learning**: Scikit-learn
- **Data Processing**: Pandas, NumPy
- **Recommendation Algorithm**: Collaborative Filtering with Cosine Similarity
- **Frontend**: HTML, CSS (via Flask templates)

## 📁 Project Structure

```
India---Travel---Tourism-Recommendation-System/
│
├── app.py                      # Main Flask application
├── model.pkl                   # Trained ML model
├── label_encoders.pkl          # Label encoders for categorical data
├── Recommandation.ipynb        # Jupyter notebook for model development
│
├── Data/                       # Dataset files
│   ├── Expanded_Destinations.csv
│   ├── Final_df.csv
│   ├── Final_Updated_Expanded_UserHistory.csv
│   └── ...
│
├── templates/                  # HTML templates
│   ├── index.html
│   └── recommendation.html
│
└── static/                     # Static files (CSS, JS, media)
    └── Travel Agency Logo Advert.mp4
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Fork the repository
- Create a feature branch
- Submit a pull request

## 📝 License

This project is open source and available for educational purposes.

## 🔗 Repository

**GitHub Repository**: [Add your repository URL here]

---

<div align="center">

**Made with ❤️ for exploring Incredible India**

⭐ Star this repo if you find it helpful!

</div>
