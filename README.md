# Heart-Disease-Detector-
A Streamlit-based web app that predicts heart disease using multiple pre-trained machine learning models.

Features
Single prediction via a form (age, sex, chest pain type, etc.)
Bulk prediction by uploading a CSV file
Model information tab showing achieved accuracies
Project Structure
app.py - Streamlit application
*.pkl - Trained model artifacts
heart.csv - Dataset used during training (included for reference)
Local Setup
1) Create a virtual environment (recommended)
python -m venv .venv
2) Install dependencies
Create a requirements.txt if you don’t already have one.

pip install streamlit pandas numpy scikit-learn plotly
3) Run the app
streamlit run app.py
Then open the shown local URL (usually http://localhost:8501).

Vercel Deployment (Recommended Approach)
Vercel does not run Streamlit apps directly as a typical serverless function. To deploy this project on Vercel without breaking functionality, use one of these approaches:

Option A (Best): Deploy as a container (Works reliably)
Create a Dockerfile that runs Streamlit.
Deploy the container to Vercel.
This keeps the Python runtime, filesystem, and model loading behavior consistent with local execution.

Note: This repository currently does not include a Dockerfile. See “Docker setup” below.

Option B: Use Streamlit Community Cloud
Deploy the app to Streamlit Community Cloud (built for Streamlit). If you specifically need the Vercel URL, you can still host a landing page on Vercel and link to the Streamlit app.

Docker setup (to enable Vercel container deployment)
Create a Dockerfile in the project root:

FROM python:3.11-slim

WORKDIR /app

# Install OS deps (optional)

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# Copy app and model artifacts
COPY . .

EXPOSE 8501

# Streamlit binds to all interfaces in containers
CMD ["streamlit", "run", "app.py", "--server.address=0.0.0.0", "--server.port=8501"]
And ensure you have a requirements.txt (example):

streamlit
pandas
numpy
scikit-learn
plotly
Then build and deploy the container using Vercel’s container workflow.

CSV Bulk Prediction
When uploading a CSV in the Bulk Predict tab, the file must contain these columns:

Age
Sex
ChestPainType
RestingBP
Cholesterol
FastingBS
RestingECG
MaxHR
ExerciseAngina
Oldpeak
ST_Slope
