# Cyber Shakti

Cyber Shakti (also presented as **DeepShield**) is a Chrome extension backed by a Python image-classification service. It lets you request an analysis of an image displayed on a web page and shows the model's `Real` or `Fake` label and score in the extension popup.

The project was created for a cyber-safety hackathon conducted by the Madhya Pradesh Police Cyber Department. Its aim is to encourage more careful evaluation of potentially manipulated media. A model result is an automated signal, not proof that media is authentic or manipulated; verify important claims with trusted sources.

## What works today

- The extension adds a **Detect Deepfake** button to sufficiently large images found on a page.
- Clicking the button sends the image to the local backend for classification.
- The popup displays the returned classification and model score, along with general safety guidance.
- A simple landing page is included in `landing/`.

**Current scope:** the `/classify` API accepts image uploads. Although the backend contains a video-frame classification helper and the UI has some file-input handling, video classification is not wired to the API end-to-end. Treat video detection as future work, not a currently supported feature.

## Architecture

```text
Web page
   |
   | content.js finds images and adds "Detect Deepfake"
   | fetches selected image and posts multipart form data
   v
Flask API (http://127.0.0.1:8000/classify)
   |
   | validates and decodes the uploaded image
   | resizes to 128 x 128 and normalizes pixel values
   v
TensorFlow/Keras CNN
   |
   | returns prediction values, best_prediction, classification
   v
Chrome extension service worker -> extension popup

landing/index.html: standalone project landing page
```

### Main components

| Path | Responsibility |
| --- | --- |
| `extension/manifest.json` | Declares the Manifest V3 extension, content script, popup, permissions, and local API host access. |
| `extension/content.js` | Finds page images, attaches detection buttons, submits image data, and forwards results to the service worker. |
| `extension/background.js` | Temporarily holds the latest result and relays it to the popup. |
| `extension/index.html`, `extension/popup.js` | Popup layout and rendering of classification results and safety tips. |
| `backend/app.py` | Flask endpoints, image decoding and preprocessing, model loading, and prediction. |
| `backend/requirements.txt` | Python runtime and ML/API dependencies. |
| `landing/index.html` | Static, Framer-generated landing page. |

## Run locally

### Requirements

- Python 3.10 (the version specified by the existing project setup)
- Google Chrome
- Internet access the first time the backend starts, so it can download the model from the configured public S3 URL

### Start the backend

From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend\requirements.txt
Set-Location backend
python app.py
```

The server listens on port `8000`. Model loading happens during startup, before the server begins accepting requests. Check that it is responding by opening `http://127.0.0.1:8000/` in a browser; the health endpoint should return a JSON status.

### Load the extension

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode**.
3. Choose **Load unpacked**.
4. Select this repository's `extension` folder.
5. Open a page with images and use the **Detect Deepfake** button on an eligible image.

Keep the backend running while using the extension. The extension is configured to contact a backend on the local machine; it is not a hosted service.

## Interpreting results

The backend labels a result `Real` when the highest model output is below `0.5`, and `Fake` otherwise. The popup formats that output as a percentage. This is the model's raw score as used by the app; the repository does not establish that it is a calibrated probability or provide independent accuracy metrics. Do not rely on a single prediction for consequential decisions.

## Documentation

- [Technical overview](TECHNICAL_README.md) — stack details, implementation choices and trade-offs, current advantages, limitations, and future scope.

## License

Released under the MIT License. See [LICENSE](LICENSE).
