# Linux Flask — Warehouse shift login

A small Linux Flask project (Python) for this. Signs a picker into a shared terminal with their face.

The worker captures at the station, the match runs against the roster, and the shift starts.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Setup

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

## Related

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Lift whatever's useful here into your own project.
