# Calories Advisor — Multimodal Food Nutrition Assistant

Streamlit web application using **Google Gemini Vision** to analyze uploaded meal photos, identify individual food items, and estimate per-item calorie and macronutrient breakdowns.

## Project Structure
```
Calories-Advisor-ChatBot/
├── app.py              # Streamlit UI & Gemini Vision nutrition prompt pipeline
├── requirements.txt    # Dependencies
└── .env                # Local env file (see Security Note)
```

## Tech Stack
Python · Streamlit · Google Generative AI · Pillow · `python-dotenv`

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Calories-Advisor-ChatBot.git
cd Calories-Advisor-ChatBot
pip install -r requirements.txt
# Set GOOGLE_API_KEY in a local .env file
streamlit run app.py
```

## Security Note
- A `.env` file is currently committed in the repository; rotate any exposed API key and remove `.env` from Git tracking (`git rm --cached .env`).

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)
