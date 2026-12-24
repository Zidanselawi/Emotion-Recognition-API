# Emotion Recognition API

A REST API for image-based emotion recognition. The service accepts an uploaded face image, preprocesses it with OpenCV and NumPy, and runs inference using an ONNX model through ONNX Runtime. The prediction is returned as a JSON response through FastAPI.

## Overview

The API currently maps the model's three output classes to the following labels:

- `0` → Angry
- `1` → Happy
- `2` → Sad

The inference pipeline resizes the input image to **256 × 256**, converts the image array to `float32`, adds a batch dimension, and passes it to the ONNX model.

## Features

- Image upload endpoint built with FastAPI.
- ONNX model inference using ONNX Runtime.
- Image preprocessing with OpenCV and NumPy.
- Support for image files with `.jpg`, `.jpeg`, and `.png` extensions.
- JSON response containing the predicted emotion and timing information.
- Interactive API documentation provided by FastAPI.

## Tech Stack

- **Python**
- **FastAPI** – REST API framework
- **ONNX Runtime** – model inference
- **OpenCV** – image processing and resizing
- **NumPy** – image array operations
- **Pillow** – image loading
- **Pydantic** – response schema validation
- **Uvicorn** – ASGI development server
- **Gunicorn** – included for process management in deployment environments

## Project Structure

```text
.
├── basic.py
└── emotions_detection/
    ├── requirements.txt
    └── service/
        ├── main.py
        ├── api/
        │   ├── api.py
        │   └── endpoints/
        │       ├── detect.py
        │       └── test.py
        └── core/
            ├── logic/
            │   ├── onnx_inference.py
            │   └── zidan.onnx
            └── schemas/
                ├── input.py
                └── output.py
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Zidanselawi/Emotion-Recognition-API.git
cd Emotion-Recognition-API
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\\Scripts\\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

The dependency file is located inside the `emotions_detection` directory:

```bash
pip install -r emotions_detection/requirements.txt
```

### 4. Start the API

The application imports its modules using the `service` package, so run Uvicorn from inside the `emotions_detection` directory:

```bash
cd emotions_detection
uvicorn service.main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Basic API health response |
| GET | `/test/` | Test endpoint |
| POST | `/detect/` | Upload an image and receive an emotion prediction |

### Predict an Emotion

Send a `multipart/form-data` request to `POST /detect/` with the image field named `im`.

Example using cURL:

```bash
curl -X POST "http://127.0.0.1:8000/detect/" \
  -F "im=@path/to/your/image.jpg"
```

Example response shape:

```json
{
  "emotion": "happy",
  "time_elapsed": "0.12",
  "time_elapsed_preprocess": "0.03"
}
```

The timing values above are illustrative only; actual inference time depends on the machine and input image.

## Model Inference

The ONNX model is stored at:

`emotions_detection/service/core/logic/zidan.onnx`

The inference code uses the model input name `input_layer_3` and output name `output_0`. It currently configures ONNX Runtime to use the CPU execution provider.

## Notes and Potential Improvements

- The model currently returns one of three labels: Angry, Happy, or Sad.
- The current preprocessing resizes images but does not include explicit face detection or face cropping in the API inference code.
- The upload endpoint checks the file extension. For stronger input validation, also validate the decoded image content and handle unreadable or corrupted files.
- The model is loaded when the application module is imported. A FastAPI lifespan handler would provide a cleaner model-loading lifecycle.
- The ONNX model path is currently relative to the working directory; resolving it relative to the Python file would make startup more reliable.
- The repository currently contains virtual-environment and Python cache directories. These should be excluded from version control using a `.gitignore` file.
- Add automated tests for valid images, unsupported formats, corrupted uploads, and inference responses.

## Author

**Zidan Selawi**

- GitHub: [@Zidanselawi](https://github.com/Zidanselawi)
