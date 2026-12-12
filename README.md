# Medical Report OCR 🧾

A lab report analyzer that reads a report (image or PDF), compares each result with its reference range, and for CBC tests adds a machine learning prediction. Available as a REST API and a command line tool.

## Features

- Reads PDF, PNG, JPG, JPEG, BMP, TIFF and WEBP files
- Extracts text with Tesseract OCR and pdfplumber
- Flags results as normal, high or low, with optional sex-specific ranges
- Warns when image quality is low
- Predicts a CBC condition, with its Arabic name and confidence score

## How It Works

```
File → Quality check → OCR → Parsing → Reference comparison → CBC prediction → JSON report
```

## Model

A `RandomForestClassifier` (200 trees) trained on CBC data (1,281 samples, reported evaluation accuracy 98.4%).

**Classes:** Healthy, Iron deficiency anemia, Leukemia, Leukemia with thrombocytopenia, Macrocytic anemia, Normocytic hypochromic anemia, Normocytic normochromic anemia, Other microcytic anemia, Thrombocytopenia.

A prediction is returned only when at least 5 core CBC values are found and confidence is 50% or higher. Values missing from the report are passed to the model as 0, which can affect the result.

## Installation

### Docker

```bash
docker build -t medical-report-ocr .
docker run -p 5000:5000 medical-report-ocr
```

### Local

Install [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) (with Arabic language data) and [Poppler](https://poppler.freedesktop.org/), then:

```bash
pip install -r requirements.txt
uvicorn app:app --port 5000 --reload
```

On Windows, update the Tesseract and Poppler paths at the top of `ocr_engine.py`.

## Usage

### API

Interactive docs: `http://localhost:5000/docs`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/analyze` | Upload a report (`file`, optional `sex`: `male` or `female`) |

```bash
curl -X POST http://localhost:5000/analyze -F "file=@report.jpg" -F "sex=male"
```

The response contains `success`, `summary`, `results`, `ml_prediction` (or `null`) and `quality_warning`.

### Command Line

```bash
python main.py report.pdf --sex female
python main.py report.jpg --json
python main.py report.jpg --crop-top 0.2 --verbose
```

## Project Structure

| File | Purpose |
|---|---|
| `app.py` | FastAPI application |
| `main.py` | Analysis pipeline and CLI |
| `ocr_engine.py` | Image checks and text extraction |
| `text_parser.py` | Finds test names and values in the text |
| `reference_values.py` | Reference ranges and test aliases |
| `report_builder.py` | Builds the final report |
| `predictor.py` | CBC model inference |
| `cbc_model.pkl`, `cbc_label_encoder.pkl`, `cbc_model_metadata.json` | Trained model files |

## ⚠️ Disclaimer

This project is for educational and decision-support purposes only. It is not a medical diagnosis and does not replace a licensed physician. OCR can misread values, so always check them against the original report.
