# A ID reader Python take on visitation desk check

Confirms approved visitors at a secure facility desk. This repo is the ID reader Python version (Python).

The desk captures a face and matches it to the pre-cleared visitor record before entry.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Going further

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

This is example code, not production. Tune the thresholds before shipping.
