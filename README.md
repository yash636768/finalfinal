# Skin Disease Detection System

A modern AI-powered web application for detecting and analyzing skin diseases using deep learning. This system can identify 5 common skin conditions: Acne, Melanoma, Peeling skin, Ring worm, and Vitiligo.

## Features

- 🧠 **AI-Powered Detection**: Uses a trained CNN model for accurate skin disease classification
- 🎯 **Multi-Class Prediction**: Detects 5 different skin conditions with confidence scores
- 💬 **AI Chatbot**: Integrated Google Gemini AI for answering skin health questions
- 📊 **Detailed Information**: Provides prevention tips, treatment options, and home remedies for each condition
- 🏥 **Dermatologist Finder**: Helps users locate nearby dermatologists
- 📱 **Responsive Design**: Modern, professional UI that works on all devices

## Tech Stack

- **Backend**: Flask (Python)
- **AI/ML**: TensorFlow, Keras
- **Frontend**: HTML, CSS, Bootstrap, JavaScript
- **AI Chat**: Google Gemini API
- **Deployment**: Heroku, Vercel (serverless)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yash636768/finalfinal.git
cd finalfinal
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up environment variables:
Create a `.env` file in the root directory:
```
GEMINI_API_KEY=your_gemini_api_key_here
```

5. Run the application:
```bash
python app.py
```

The app will be available at `http://localhost:5000`

## Model Information

The system uses a pre-trained CNN model (`skindisease.h5`) that can classify:
- Acne
- Melanoma
- Peeling skin
- Ring worm
- Vitiligo

## API Endpoints

- `GET /` - Main application page
- `POST /predict` - Upload image for disease prediction
- `GET /find-dermatologist` - Dermatologist finder page
- `POST /chat` - AI chatbot endpoint

## Deployment

### Heroku
The app includes a `Procfile` for Heroku deployment. Make sure to set environment variables in Heroku dashboard.

### Vercel
The `vercel.json` configuration is included for serverless deployment on Vercel.

## Important Notes

⚠️ **Medical Disclaimer**: This application is for informational purposes only and should not replace professional medical advice. Always consult with a qualified healthcare provider for diagnosis and treatment.

## License

This project is open source and available for educational purposes.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

