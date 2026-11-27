# Indian Paper Currency Classification

A Flask web application for classifying uploaded images of Indian paper currency denominations using a deep-learning model.

## Overview

The application accepts a PNG or JPEG image, validates and stores the upload, sends it through the inference workflow, and returns the predicted label. It includes cross-origin support, CSRF protection, optional S3 upload handling, and Sentry integration for error monitoring.

## Features

- Upload Indian currency images for prediction
- Supports PNG, JPG, and JPEG files
- Flask API and browser-based frontend
- TensorFlow/Keras-based inference workflow
- CSRF protection and CORS support
- S3-backed upload integration
- Error monitoring through Sentry

## Technology Stack

Python · Flask · TensorFlow · Keras · NumPy · Pillow · boto3 · Sentry

## Project Structure

```text
.
├── app/
│   ├── main.py               # Flask application and upload endpoint
│   ├── templates/            # Frontend templates
│   └── static/               # CSS, JavaScript, and image assets
├── config/                   # Application settings
├── processing/               # File handling and prediction helpers
├── requirements.txt          # Python dependencies
└── wsgi.py                   # WSGI entry point
```

## Getting Started

### Prerequisites

- Python 3.9 or later
- pip
- Cloud configuration required by the application's S3 and Sentry integrations

### Installation

```bash
git clone https://github.com/Akashshiva/Indian_Paper_Currency_Classification.git
cd Indian_Paper_Currency_Classification
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
```

Configure secrets and cloud-service settings outside source control before starting the application.

### Run Locally

```bash
python app/main.py
```

Then open the local URL shown by Flask and upload a supported currency image.

## API Behavior

A successful upload returns JSON containing the available labels and prediction data. Invalid or unsupported uploads return a descriptive error response.

## Limitations

- Predictions are only as reliable as the training data and image quality.
- This is an educational computer-vision project, not a currency-authentication or anti-counterfeiting system.
- Do not commit API keys, cloud credentials, or Sentry DSNs.

## License

No license has been specified. Add a license before using or distributing this project beyond personal or educational purposes.
