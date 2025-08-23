```markdown
# SpamDetect

SpamDetect is a machine learning project designed to classify spam/scam calls and track their location. It combines audio transcription, natural language processing, and location tracking to provide insights into potentially fraudulent calls.  

---

## Features
- **Spam/Scam Call Classification** using scikit-learn’s Random Forest Classifier.  
- **Location Tracking** with OpenCage API for pinpointing caller location and Google Maps API for visualization.  
- **Speech-to-Text Conversion** using OpenAI’s Whisper package for call audio input.  
- **Conversation Analysis** with NLTK for natural language processing.  
- **Web Interface** built using Flask for backend and HTML/CSS for frontend design.  

---

## Tech Stack
- **Languages/Frameworks:** Python, Flask, HTML, CSS  
- **Machine Learning:** scikit-learn (Random Forest Classifier)  
- **APIs:** OpenCage API, Google Maps API  
- **NLP & Speech:** Whisper, NLTK  

---

## Dataset
A dummy dataset was created manually for training and testing.  
The dataset includes:  
- Caller Number  
- Call Time  
- Call Duration  
- Hour of Call  
- Frequency of Calls  
- Conversation Transcript  

---

## Project Structure
```

SpamDetect/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
├── static/
│   ├── css/
│   └── js/
└── data/
└── dummy\_dataset.csv

````

---

## Installation
Clone the repository and install dependencies:

```bash
git clone <repository_url>
cd SpamDetect
pip install -r requirements.txt
````

---

## Usage

Run the application with:

```bash
python app.py
```

This will start the Flask server and open the web interface in your browser.

---

## Future Improvements

* Reduce model overfitting for better accuracy.
* Improve classification capabilities with advanced models.
* Integrate real-time call monitoring.

---

## Author

Project developed by **\[Your Name]**.

```
```
