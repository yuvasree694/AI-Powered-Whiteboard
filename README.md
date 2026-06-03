# Math Notes Calculator

## Overview

Math Notes Calculator is a web application that allows users to solve mathematical expressions from handwritten or uploaded images. The application processes images, extracts mathematical content, and returns calculated results through a FastAPI backend.

## Features

* Upload handwritten math notes as images
* Image processing and analysis
* Mathematical expression recognition
* Automatic calculation of results
* REST API using FastAPI
* Cross-Origin Resource Sharing (CORS) support

## Technologies Used

### Backend

* Python
* FastAPI
* Uvicorn
* Pillow (PIL)

### Additional Libraries

* Base64 Image Processing
* Image Analysis Utilities

## Project Structure

```text
math-notes/
├── calc-be/
│   ├── apps/
│   │   └── calculator/
│   │       ├── route.py
│   │       └── utils.py
│   ├── main.py
│   ├── constants.py
│   └── schema.py
```

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the backend folder:

```bash
cd calc-be
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Configure environment variables in `.env`.

5. Start the server:

```bash
python main.py
```

or

```bash
uvicorn main:app --reload
```

## API Endpoint

### Health Check

```http
GET /
```

Response:

```json
{
  "message": "Server is running"
}
```

### Calculate from Image

```http
POST /calculate
```

Request Body:

```json
{
  "image": "base64_encoded_image",
  "dict_of_vars": {}
}
```

## Future Enhancements

* Support for complex mathematical equations
* User authentication
* Calculation history
* Export results
* Improved OCR accuracy

## Author

YUVASREE T
