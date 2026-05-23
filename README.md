# GeoGuessr Assistant Documentation

documentation for the GeoGuessr Assistant project.

Upstream repository: https://github.com/yacine204/geoGuessr_Assistant
Project landing page: https://yacine204.github.io/geoGuessr_Assistant/

## Overview

GeoGuessr Assistant is a project that analyzes street-level images to extract geographic clues using computer vision and text analysis. It combines object detection, OCR, and OpenStreetMap queries to suggest likely locations.

## Components

- assistant_logic: detection, OCR, and geolocation logic
- backend: API server for the assistant
- frontend: web UI chatbot
- data_prep: dataset preparation and training utilities

## Prerequisites

- Python 3.10+
- Node.js 
- Preferably linux
## Setup

1. Clone the upstream repository.
2. Create and activate a virtual environment.
3. Install Python dependencies from requirements.txt.
4. Install frontend dependencies with npm.

## Run

- Backend: start the API server from backend.
- Frontend: start the dev server from frontend.
- Standalone: run assistant_logic with a path to an image.

## Model weights

Default weights are stored in assistant_logic/yolo_pts/best2.pt.

## License

MIT
