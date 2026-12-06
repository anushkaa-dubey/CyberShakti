# Cyber Shakti: Technical Overview

This document describes the technologies and behavior visible in the current repository. It distinguishes implemented behavior from possible future improvements; it does not claim that the project has measured model accuracy or production deployment characteristics.

## Technology stack

| Layer | Technology | Role in this project |
| --- | --- | --- |
| Browser integration | Chrome Extension Manifest V3 | Runs the content script on web pages, declares permissions, and provides a popup and service worker. |
| Browser-side code | JavaScript, HTML, CSS | Finds image elements, creates the detection control, sends image data, passes results between extension components, and renders the popup. |
| API | Python 3.10, Flask 3, Flask-CORS | Serves the health and test endpoints and accepts image classification requests at `/classify`. |
| Model execution | TensorFlow 2.15, Keras | Loads the serialized CNN and runs predictions. |
| Image handling | OpenCV, NumPy, Keras image utilities | Decodes uploaded images, resizes pixels to `128 x 128`, converts them to arrays, and scales pixel values to `0..1`. |
| Model delivery | `requests`, public S3 object | Downloads the `.h5` model when the backend process initializes; the loader caches the in-process model. |
| Landing page | Static HTML exported by Framer | Supplies project/marketing content independently of the extension and API. |

The pinned and unpinned package versions are listed in [`backend/requirements.txt`](backend/requirements.txt). The extension has no JavaScript package manifest or frontend build step; its source files are loaded directly by Chrome.

## Request and inference flow

1. `extension/content.js` scans a page for `<img>` elements and attaches a **Detect Deepfake** button to images larger than 80 by 80 displayed/natural pixels. A `MutationObserver` and periodic scan discover images added later.
2. When clicked, the content script fetches the image URL, wraps the response as a file, and sends it as multipart form data under the field name `mediaFile` to `http://127.0.0.1:8000/classify`.
3. The Flask route checks for an upload and image content type, writes a temporary file, decodes the bytes with OpenCV, then removes the temporary file during cleanup.
4. The image is resized to `128 x 128`, converted to an array, and divided by 255. The TensorFlow/Keras model predicts an output.
5. The backend returns a JSON object containing `predictions`, `best_prediction`, and `classification`. The label threshold in the current code is `0.5`.
6. The content script sends the result to `background.js`. The service worker retains the latest result until `popup.js` requests it and then clears it. The popup displays the label, score, and corresponding general guidance.

The backend also exposes `GET /` as a basic health check and `GET /test` as a model-loading diagnostic.

## Why this stack fits the implementation

These are practical reasons the current codebase uses this combination, not claims that alternatives were evaluated in a formal benchmark:

- **Python with TensorFlow/Keras:** the model is a Keras-compatible `.h5` artifact and inference is performed in Python. This keeps preprocessing and inference in the same runtime as the existing model tooling.
- **Flask:** the service needs a small multipart upload endpoint and a couple of diagnostic routes. Flask provides those without introducing a larger application framework or a separate API project.
- **OpenCV and NumPy:** OpenCV decodes and resizes image data, while NumPy provides arrays for preprocessing and model input.
- **A Chrome extension:** the browser content script can place an action next to images in the context where a user encounters them. The service worker and popup keep the result UI within the extension.
- **Local HTTP API:** the browser extension delegates model execution to the Python service. This avoids packaging the TensorFlow model/runtime inside the extension, at the cost of requiring a separately running backend.
- **Static landing page:** the landing page is a static export, so it does not require the inference API or a frontend build pipeline.
- **No database:** the current flow handles a request, returns its prediction, and keeps only the latest result in service-worker memory. There is no current account, history, or persistent application data feature that requires a database.

### Alternatives not used in the current implementation

- **In-browser inference (for example, TensorFlow.js):** not used; the checked-in browser code sends image data to the Python service instead. A browser model conversion and equivalent preprocessing would be needed before replacing that API.
- **A larger API framework or asynchronous task queue:** not used; the API currently exposes a small synchronous classification workflow. Queued processing may be appropriate if larger uploads or video analysis are added.
- **Cloud-hosted inference:** not used by the app's request flow. The backend runs locally; the model file itself is downloaded from a public S3 URL during startup.
- **A frontend framework/bundler:** not used by the extension's UI. The popup and content script are plain web files loaded by Chrome.

## Model loading and prediction details

- The model URL is a constant in `backend/app.py`; it is not currently configurable through environment variables.
- The loader downloads the model to `temp_model.h5`, loads it, and removes that downloaded file after successful loading. A local `models/cnn_model.h5` fallback is attempted if loading from S3 fails.
- `@lru_cache(maxsize=1)` caches the loader's result within the running Python process. The application also loads the model at module initialization, so the model must be available before Flask starts serving requests.
- The image route accepts JPEG, PNG, and several video filename extensions in its extension allowlist, but it additionally requires an `image/*` MIME type and decodes the upload as an image. Therefore, the route does not currently provide working video classification.
- The `classify_video` helper samples video frames and predicts them but is not called by a Flask route.
- `best_prediction` is the maximum value in the model output array. The implementation uses it both as the displayed score and as the threshold input. No calibration procedure, model evaluation report, or ground-truth benchmark is included in the repository; the displayed percentage should not be interpreted as a proven probability of manipulation.

## Current advantages

- **In-page interaction:** image checks can be initiated where the media is encountered, without manually copying an image into a separate application.
- **Clear component boundaries:** browser integration, API/model inference, and static landing page are kept in separate folders.
- **Local inference service:** uploaded image requests are sent to a service running on the user's machine rather than to a project-hosted prediction API.
- **Accessible implementation:** extension code is plain JavaScript/HTML/CSS and the backend uses a conventional Python web stack.
- **Actionable presentation:** the popup pairs a result with general reminders to verify sources and avoid spreading suspicious media.

These are product and implementation characteristics, not evidence that the detector is accurate, robust to adversarial inputs, or suitable for high-stakes use.

## Current limitations and integration gaps

- Video classification is not available end-to-end. The video helper is unused by the Flask routes, and the `/classify` route decodes image bytes.
- The backend requires image MIME types, while the extension's generic file-input listener can attempt to submit files that the API will reject.
- The extension fetches the page image URL from a content script. Some origins may prevent that fetch through browser cross-origin restrictions; failure is surfaced to the console and popup result flow.
- The backend allows cross-origin requests broadly through Flask-CORS. This is a local development configuration and should be restricted before exposing the service beyond a trusted local setup.
- The model is obtained from a remote public URL at startup, which makes startup depend on network availability unless the local fallback model is provided.
- No automated tests, bundled model weights, model provenance details, or quantified detection quality results are present in the repository.
- A prediction can be wrong. The score is not documented as calibrated, and popup advice should be treated as general guidance rather than a verdict.

## Future scope

Potential improvements, in suggested order:

1. **Make image handling reliable:** unify API URLs, validate uploads and sizes consistently, improve errors shown to users, and test cross-origin image handling.
2. **Implement video support end-to-end:** add a dedicated video upload/API path, validate supported codecs and size/duration limits, sample frames predictably, aggregate frame outputs with a documented method, and show progress/results in the extension.
3. **Improve model trustworthiness:** document model source and training/evaluation data, measure precision/recall and false-positive/false-negative rates on representative data, and calibrate scores before presenting them as confidence.
4. **Improve the extension UX:** show loading and failure states, support retries, avoid repeatedly scanning the full page where possible, and handle dynamically inserted or removed images robustly.
5. **Harden deployment:** configure the model URL and service settings outside source, add request limits and timeouts, restrict CORS and host access, and use a production WSGI server for any non-development deployment.
6. **Expand privacy and accessibility:** clearly explain when image bytes are transmitted to the local service, minimize retention, provide keyboard-accessible controls and status announcements, and document supported browsers.
7. **Add maintainability checks:** create focused tests for preprocessing, route validation, threshold behavior, extension messaging, and failure cases; add reproducible dependency and model setup instructions.

Any video support, measured accuracy, production hosting, or model improvements listed above are proposals only; they are not currently delivered by this repository.
