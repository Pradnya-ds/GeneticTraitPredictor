# Genetic Trait Predictor

A full-stack web application that predicts offspring traits and genetic disease probabilities based on parental information.

## Features

- **Trait Prediction**: Predict child's eye color, hair color, blood type, height, and weight based on parental genetics
- **Disease Risk Assessment**: Calculate probabilities for 8 genetic conditions including Color Blindness, Diabetes, Down Syndrome, and more
- **Expert Consultation**: Connect with genetic counselors and medical specialists
- **Modern UI**: Beautiful gradient design with smooth animations and responsive layout

## Tech Stack

### Frontend
- React with Vite
- TailwindCSS for styling
- React Router for navigation
- Axios for API calls
- Framer Motion for animations

### Backend
- Python Flask
- Flask-CORS for cross-origin requests
- NumPy for probability calculations
- scikit-learn (ready for ML model integration)

## Project Structure

```
.
├── frontend/          # React frontend application
│   ├── src/
│   │   ├── pages/    # Page components (Home, PredictionForm, Results, Consultancy)
│   │   ├── App.jsx   # Main app component with routing
│   │   └── main.jsx  # Entry point
│   └── package.json
│
├── backend/          # Python Flask backend
│   └── app.py        # Flask API with prediction logic
│
└── README.md
```

## How to Run

### Backend (Port 8000)
The Flask backend runs on port 8000 and provides the following endpoints:
- `POST /predict` - Predicts offspring traits and disease probabilities
- `GET /doctors` - Returns list of genetic specialists
- `GET /health` - Health check endpoint

The backend is already running via the Backend workflow.

### Frontend (Port 5000)
The React frontend runs on port 5000 and is accessible through the webview.

The frontend is already running via the Frontend workflow.

## Usage

1. **Home Page**: Click "Start Prediction" to begin
2. **Prediction Form**: Enter information for both parents:
   - Name, Gender, Age
   - Blood Type (A, B, AB, O)
   - Eye Color (Brown, Blue, Green, Hazel)
   - Hair Color (Black, Dark Brown, Brown, Light Brown, Blonde, Red)
   - Height (cm) and Weight (kg)
3. **Results**: View predicted child traits and disease probabilities
4. **Consultancy**: Browse genetic specialists and book consultations

## Genetic Prediction Logic

The application uses rule-based genetic inheritance patterns:

- **Eye Color**: Follows Mendelian genetics with brown being dominant
- **Hair Color**: Based on dominant/recessive allele combinations
- **Blood Type**: Uses standard blood type inheritance rules (ABO system)
- **Height**: Calculated from parental average with gender-based adjustments
- **Disease Probabilities**: Calculated using parental BMI, age, and genetic factors

## Disease Risk Assessment

The app assesses probabilities for:
- Color Blindness (X-linked recessive)
- Diabetes (lifestyle and genetic factors)
- Down Syndrome (age-related risk)
- Birth Asphyxia
- Leigh Syndrome
- Lactose Intolerance
- Cystic Fibrosis
- Mitochondrial Myopathy

## Future Enhancements

- Integrate actual ML model trained on genetic datasets
- Add user authentication and prediction history
- Implement real doctor booking system with calendar
- Add data visualization charts for probabilities
- PDF export functionality for results

## API Endpoints

### POST /predict
Request:
```json
{
  "parent1": {
    "name": "John",
    "gender": "male",
    "age": 30,
    "bloodType": "A",
    "eyeColor": "brown",
    "hairColor": "black",
    "height": 180,
    "weight": 75
  },
  "parent2": {
    "name": "Jane",
    "gender": "female",
    "age": 28,
    "bloodType": "B",
    "eyeColor": "blue",
    "hairColor": "blonde",
    "height": 165,
    "weight": 60
  }
}
```

Response:
```json
{
  "success": true,
  "predictedTraits": {
    "gender": "male",
    "eyeColor": "brown",
    "hairColor": "dark brown",
    "bloodType": "AB",
    "height": 175.3,
    "weight": 3.4
  },
  "diseaseProbabilities": {
    "Color Blindness": {
      "probability": 5.2,
      "description": "X-linked recessive disorder affecting color perception",
      "risk_level": "Low to Moderate"
    },
    ...
  }
}
```

### GET /doctors
Returns list of available genetic specialists with their contact information and availability.

## License

This project is built for educational and demonstration purposes.
