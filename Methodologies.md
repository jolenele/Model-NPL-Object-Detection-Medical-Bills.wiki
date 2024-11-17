* Character Recognition: Uses Google ML Kit’s Text Recognition API to identify text in various orientations and lighting conditions, suitable for different invoice formats.
* Image Capture: Integrates Android’s CameraX or Camera2 API to capture new images or use images from the gallery.
* Image Preprocessing (Optional): Employs OpenCV for preprocessing, such as grayscale conversion and deskewing, to improve OCR performance.
* Text Parsing: Identifies key fields like total cost using regex and context-based parsing to classify and interpret invoice sections accurately.
* Labeling Detected Areas: Adds visual labels to detected areas to show users important sections like costs, aiding in verification.
