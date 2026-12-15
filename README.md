# Image-Classifier
An interactive web application built with TensorFlow.js and Google's Teachable Machine to classify images using a pre-trained machine learning model directly in the browser.

## Run locally

1. Export an **image** model from Google Teachable Machine using the TensorFlow.js export option. Download the export and place `model.json`, `metadata.json`, and the weight file or files alongside `image-classifier.html` inside a folder named `my_model/`. The model export is required and is not bundled in this repository.
2. From the repository folder, start a local HTTP server with Python 3: `python -m http.server 8000` (or `py -m http.server 8000` on Windows).
3. Open [http://localhost:8000/image-classifier.html](http://localhost:8000/image-classifier.html), then select an image file. The page displays a confidence percentage for each model class.

The browser needs internet access to load TensorFlow.js and the Teachable Machine library from jsDelivr. If model loading fails, check that `my_model/` contains the full export and that the page is open via `http://localhost`, rather than a `file://` URL.
