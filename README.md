🧠🏡 Isha_Raut_House_Price_Prediction (Gen AI Project)

An intelligent AI-powered House Price Prediction system that leverages Machine Learning to generate accurate property price estimates based on user-provided inputs.

This project demonstrates how Generative AI concepts and predictive modeling can be applied to real-world problems like real estate pricing. The system analyzes key features such as bedrooms, bathrooms, living area, house condition, and nearby facilities to generate price predictions instantly.

🚀 Live Demo
🔗 https://isharappousepriceprediction-fkbssuwwqpaorrht4pphdy.streamlit.app/

🚀 Features
🤖 AI-powered price prediction
⚡ Real-time results using Streamlit
🧠 Optimized model using Random Search (hyperparameter tuning)
📊 Data-driven decision making
🎯 Simple and interactive UI

🛠️ Tech Stack
Python
NumPy
Streamlit
Scikit-learn
Joblib

📂 Project Structure
Isha_Raut_House_Price_Prediction/
│
├── app.py                    # Streamlit application (UI + prediction logic)
├── House Price India.csv     # Dataset used for training the model
├── Random_search.pkl         # Trained ML model (saved using joblib)
├── requirements.txt          # Project dependencies
└── README.md                 # Project documentation

▶️ How to Run
1. Clone the repository
git clone <your-repo-link>
cd Isha_Raut_House_Price_Prediction
2. Install dependencies
pip install -r requirements.txt
3. Run the application
streamlit run app.py

📊 How It Works
Loads a trained ML model using joblib
Accepts user inputs via Streamlit interface
Converts inputs into a structured NumPy array
Uses the trained model to generate house price predictions
Displays results instantly on the screen

💡 Future Improvements
Integrate real-time datasets
Enhance model accuracy with advanced algorithms
Deploy on additional cloud platforms
Add AI-based recommendations (e.g., best locations)

⚠️ Note
This project uses predictive AI (Machine Learning). While it is not a large language model, it aligns with Generative AI principles by generating intelligent outputs based on learned data patterns.
