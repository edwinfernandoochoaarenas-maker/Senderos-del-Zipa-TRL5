# Senderos del Zipa — Vehicle Access Control Prototype

Python academic prototype for exploring vehicle access control using image processing, OCR and remote event notifications.

## Project structure

```text
.
├── codigo2.py              # Main Tkinter application
├── residentes.txt          # Synthetic test plate list; replace with safe test data
├── requirements.txt        # Python dependencies
├── .env.example            # Configuration template (copy to .env)
├── diagnostics/
│   ├── README.md
│   ├── camara.py           # Local webcam check
│   └── conexion.py         # IP-camera connectivity check
└── README.md
```

## Features and architecture

1. **Image input:** obtains frames from a configured camera endpoint.
2. **Computer vision:** uses OpenCV to crop and preprocess the plate region.
3. **OCR:** Tesseract/pytesseract extracts candidate alphanumeric text.
4. **Local validation:** compares the recognized text against the local test list.
5. **Notifications:** sends event messages through the Telegram Bot API when credentials are configured.
6. **Desktop interface:** Tkinter displays the camera feed and recognition status.

## Technology

Python 3 · OpenCV · Tesseract OCR · pytesseract · Pillow · Requests · NumPy · Tkinter · Telegram Bot API.

## Setup

1. Install Python 3.10 or later.
2. Install Tesseract OCR and ensure its executable is available. If it is installed in a non-standard location, update the path in `codigo2.py`.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env` and set `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` and `CAMERA_URL` in your local environment. The application reads environment variables; it does not load the .env file automatically.
5. On Windows PowerShell, set variables for the current session, for example:

   ```powershell
   $env:TELEGRAM_BOT_TOKEN="your-new-token"
   $env:TELEGRAM_CHAT_ID="your-chat-id"
   $env:CAMERA_URL="http://your-camera-host:8080/shot.jpg"
   python codigo2.py
   ```

6. On macOS/Linux, export the same variables before running `python codigo2.py`.

The diagnostic scripts in `diagnostics/` are optional and can be run independently.

## Security — action required

A historical version of this repository contained a Telegram bot credential in source code. The current application code has been changed to read credentials from environment variables, but **the exposed token must be revoked in BotFather and replaced before use**.

Removing a secret from the latest file does not erase it from previous Git commits. After revoking the token, review whether Git history should be rewritten; that operation changes commit history and affects existing clones.

Never commit `.env`, bot tokens, chat IDs, camera credentials, private IP details or real resident/vehicle data. The `.gitignore` excludes local environment files. Use synthetic test plates only.

## Known limitations

This is an academic prototype, not a production-ready security system. Before any real deployment, address:
- Thread-safe Tkinter updates through the main event loop.
- Robust exception handling and structured logging.
- Modular separation of UI, camera, OCR, validation and notifications.
- Secure and auditable storage.
- OCR accuracy testing across lighting, angle and image-quality conditions.
- Privacy, consent and data-retention controls.

## Academic context

Developed as an academic Systems Engineering project at Universidad Nacional Abierta y a Distancia (UNAD).

## Author

**Edwin Fernando Ochoa Arenas**  
[GitHub profile](https://github.com/edwinfernandoochoaarenas-maker)

---
*Educational prototype. Not intended for production access-control or security use.*
