AI-Based Spell and Grammar Correction Web Application

This project is a Flask-based NLP web application that performs spell checking and grammar correction on user-input text and uploaded text files. The backend is powered by a custom SpellCheckerModule built using TextBlob for spell correction and GingerIt for grammar analysis.

For spell correction, the application splits the input text into individual words and uses TextBlob’s probabilistic correction model to suggest the most likely correct spelling. For grammar correction, it uses GingerIt’s parsing engine to detect grammatical errors, extract identified mistakes, and return both the list of errors and the total error count.

The system follows a modular architecture where the NLP logic is separated from the Flask routing layer, ensuring clean design and maintainability. This project demonstrates practical implementation of NLP techniques, API integration, text preprocessing, and deployment of language-processing models into a real-time web application.

Technologies used: Python, Flask, TextBlob, GingerIt, HTML (Jinja Templates).
