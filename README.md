# Senderos del Zipa — Vehicle Access Control Prototype

A Python-based academic prototype exploring automated vehicle access control for residential communities through license-plate image processing and remote notifications.

## Overview
The prototype combines local image processing with a notification workflow:
- **Computer vision:** OpenCV-based image processing.
- **Optical character recognition:** Tesseract OCR through pytesseract.
- **Resident lookup:** comparison of recognized plate text against a local resident list.
- **User interface:** desktop interface built with Tkinter.
- **Notifications:** Telegram Bot API integration for remote alerts.

Developed as part of the Systems Engineering degree project at Universidad Nacional Abierta y a Distancia (UNAD).

## Architecture
1. **Video/image input** — receives frames from a configured camera or IP Webcam source.
2. **Image processing** — applies image-processing operations to improve plate-text extraction.
3. **OCR** — attempts to extract alphanumeric plate text with Tesseract.
4. **Local validation** — checks the extracted value against the configured resident dataset.
5. **Notification** — sends an event notification through Telegram when the integration is configured.

## Technology stack
Python 3 · OpenCV · Tesseract OCR · pytesseract · Pillow · Requests · NumPy · Tkinter · Telegram Bot API.

## Setup
1. Install Python 3.10 or later.
2. Install Tesseract OCR and ensure the executable is available on your system PATH.
3. Install the Python dependencies used by the application:
   pip install opencv-python pytesseract pillow requests numpy
4. Configure the video source and local data file using your own test environment.
5. Review the security notes below before running the prototype.

## Security notice
**Do not publish bot tokens, chat identifiers, passwords, camera credentials, private IP addresses or real resident information.** A previous version of this project contained a Telegram credential in source code. That credential must be revoked and replaced by its owner; deleting it from the latest file alone does not remove it from Git history.

The application code must be updated to read Telegram credentials from environment variables before enabling notifications. Do not add real credentials to this repository.

Use synthetic resident records and test images only. Do not upload residents' personal data or identifiable vehicle images.

## Limitations and future improvements
This is an academic prototype, not a production-ready access-control or security product. Further engineering work should include:
- Secure configuration through environment variables.
- Thread-safe Tkinter updates using the main event loop.
- Robust exception handling and structured logging.
- Separation of interface, OCR, validation and notification modules.
- Persistent, access-controlled storage and audit trails.
- Evaluation of OCR accuracy under different lighting, angles and image quality.
- Privacy, consent and retention controls for images and resident records.

## Academic context
- **Institution:** Universidad Nacional Abierta y a Distancia (UNAD)
- **Program:** Systems Engineering
- **Project:** Senderos del Zipa
- **Type:** Academic prototype

## Author
**Edwin Fernando Ochoa Arenas**  
[GitHub profile](https://github.com/edwinfernandoochoaarenas-maker)

---
*Educational prototype. Do not deploy in a real residential security environment without a complete security, privacy and reliability review.*
