# SWYNEX Final AI Application

## Project Overview
This project is an AI-powered Sentiment Analyzer developed using Python and Streamlit as part of the SWYNEX Technologies internship.

## 1. Problem
Understanding the sentiment of written text manually can take time. This application helps identify whether a given text expresses a Positive, Negative, or Neutral sentiment.

## 2. Method
- Developed using Python and Streamlit.
- Integrated with the Gemini AI API.
- Accepts user text as input.
- Analyzes the text and predicts its sentiment.
- Provides a short explanation for the prediction.
- Supports Positive, Negative, and Neutral results.
- Includes input validation for empty text.
- Input limit: 2000 characters.

## 3. Demo
The application was tested using different text examples:
- Positive sentiment
- Negative sentiment
- Neutral sentiment
- Empty input validation

Test screenshots can be added to this repository to demonstrate the application results.

### Run Locally
1. Clone this repository.
2. Install the required packages:

   pip install -r requirements.txt

3. Run the application:

   streamlit run app.py

## 4. Limitations
- Sentiment predictions may not always be accurate.
- Sarcasm and complex language may be difficult to interpret.
- Results depend on the AI model's response.
- The application has a 2000-character input limit.
- An internet connection and valid API configuration may be required.

## 5. Ethics
- AI predictions should be reviewed by humans.
- The application should not be used for high-stakes decisions.
- Users should avoid entering sensitive personal information.
- AI-generated results may contain errors or bias.

## Technologies Used
- Python
- Streamlit
- Gemini AI API
