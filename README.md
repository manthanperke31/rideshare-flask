# Driver identity check (Linux Flask, Python)

Confirms the driver who starts a rideshare shift. Written in Python, targeting Linux Flask.

The driver takes a selfie at shift start, matched to the account photo, with liveness on.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Build and run

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## Full pipeline

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Only tested on the hardware I had around, so your mileage may vary.
