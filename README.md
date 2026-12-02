# AI-Based Microwave Antenna Defect Detection Using Deep Learning

## Project overview
This project proposes a deep-learning-based preliminary inspection system that classifies visible microwave antenna conditions from images.

## Problem
Physical antenna defects such as cracks, damaged patch regions and feed-line abnormalities may be difficult to inspect consistently through manual visual examination alone.

## Objectives
- Prepare a labelled antenna-image dataset.
- Train a transfer-learning image classifier.
- Predict Normal, Crack or Other Defect for a new image.
- Display the predicted class and confidence score.
- Evaluate using accuracy, precision, recall, F1-score and confusion matrix.

## Proposed technology
- Model: MobileNetV2 or EfficientNet (final choice to be documented).
- Backend: Python FastAPI.
- Frontend: Next.js/React.
- Image processing: OpenCV or Pillow.
- Database: MongoDB Atlas (optional).

## Repository structure
Document the actual source-code folders here. Do not list folders that do not exist.

## Setup and execution
Add verified installation and run commands after implementation. Include environment-variable examples without real secrets.

## Dataset
Explain class definitions, source/licensing and how to prepare the data. Do not upload restricted images.

## Model
Explain how to train or obtain the model artifact and how the class mapping is maintained.

## API
Document actual endpoints and example requests/responses.

## Evaluation
Insert measured test results only after final evaluation.

## Limitations
The system analyses visible image patterns and does not replace RF testing or expert inspection.

## Project status
See `PROJECT-STATUS.md`.
