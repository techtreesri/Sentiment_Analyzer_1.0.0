Retro Sentiment Analyzer
A Flask-based web application that performs sentiment analysis on user-input text using TextBlob and NLTK's VADER sentiment analysis tools. The app features a retro-styled interface with a green-on-black terminal aesthetic, complete with a blinking result display.
Table of Contents

Overview
Features
Installation
Usage
File Structure
Dependencies
Contributing
License

Overview
This project is a web application built with Flask that allows users to input a sentence and receive a sentiment analysis (Positive 😊, Negative 😞, or Neutral 😐). It uses two sentiment analysis libraries:

TextBlob: Provides polarity and subjectivity scores.
NLTK VADER: Provides detailed sentiment scores, with the compound score determining the overall sentiment.

The app is styled with a retro, terminal-like design, featuring a green-on-black color scheme and a blinking effect for the result.
Features

Input a sentence and get instant sentiment analysis.
Combines TextBlob and VADER for robust sentiment scoring.
Displays detailed analysis, including:
TextBlob polarity and subjectivity.
VADER sentiment scores (positive, negative, neutral, and compound).


Retro-themed UI with a blinking result animation.
Responsive design for easy use on various devices.

Installation
Follow these steps to set up and run the project locally:

Clone the repository:
git clone https://github.com/your-username/retro-sentiment-analyzer.git
cd retro-sentiment-analyzer


Set up a virtual environment (optional but recommended):
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate


Install dependencies:
pip install -r requirements.txt


Run the application:
python app.py


Open your browser and navigate to http://127.0.0.1:5000/.


Usage

Open the application in your browser (http://127.0.0.1:5000/).
Enter a sentence in the input field (e.g., "I love this project!").
Click the "Analyze" button.
View the sentiment result (Positive 😊, Negative 😞, or Neutral 😐) along with detailed scores:
TextBlob Polarity: Measures sentiment on a scale from -1 (negative) to 1 (positive).
TextBlob Subjectivity: Measures subjectivity from 0 (objective) to 1 (subjective).
VADER Scores: Includes positive, negative, neutral, and compound scores.



File Structure
retro-sentiment-analyzer/
│
├── app.py                   # Main Flask application
├── templates/
│   └── index.html           # HTML template for the web interface
├── requirements.txt         # List of Python dependencies
└── README.md                # Project documentation (this file)

Dependencies
The project requires the following Python libraries:

Flask==3.0.3 (or latest compatible version)
textblob==0.18.0.post0
nltk==3.9.1

Install them using:
pip install flask textblob nltk

The app.py script automatically downloads the NLTK vader_lexicon dataset on first run.
Contributing
Contributions are welcome! To contribute:

Fork the repository.
Create a new branch (git checkout -b feature/your-feature).
Make your changes and commit (git commit -m "Add your feature").
Push to your branch (git push origin feature/your-feature).
Open a Pull Request.

Please ensure your code follows the existing style and includes relevant tests.
License
This project is licensed under the MIT License. See the LICENSE file for details.
