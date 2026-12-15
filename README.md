# Ad-SuperSense

**1st place, Google DeepMind Gemini 3 Hackathon, Paris (2026)** · $50,000 in Gemini API credits · [Featured by 42 Paris](https://www.linkedin.com/posts/42paris_42paris-42beyondthecode-activity-7441881588356833280-Qgoc)

AI ad insertion for YouTube creators: find the moments in a video where an ad fits, then generate an ad that blends into the scene, in the creator's own setting.

<!-- Add a screenshot or a GIF of the demo here: ![Demo](docs/demo.png) -->

## How it works

1. **Find the ad slots** (`backend/src/hotspot_detector.py`). The detector reads the video's retention curve exported from YouTube Studio, finds its peaks with SciPy, and detects scene cuts with OpenCV (HSV histogram difference between frames). Each retention peak is matched to the nearest scene cut, so the ad starts where viewers are watching and the picture already changes. For each slot it extracts two frames: one second before the cut, and at the cut.
2. **Generate the ad** (`backend/src/generate_ad.py`). Gemini 3.1 Flash Image composites the product into the frame. Veo 3.1 then generates an intro clip and an outro clip that interpolate between the original frames and the product shot, with a spoken script. The clips are merged into one ad video.
3. **Serve it** (`backend/src/main.py`). A FastAPI service exposes the pipeline:

| Route | What it does |
|---|---|
| `POST /analyze` | Upload a video and its retention CSV, get the top N ad slots |
| `GET /hotspots/{video_id}` | Download a YouTube video with yt-dlp and return its ad slots (uses a sample retention curve) |
| `GET /generate-ad` | Generate the ad video for one slot and a product image |

4. **Show it to the creator** (`browser-extension/`). A Chrome extension built with Plasmo adds the ad slots to the YouTube Studio upload flow. `app/` holds a TypeScript prototype of the slot scoring and a CLI used during the demo; its Gemini call is a stub, the real Gemini and Veo calls live in `backend/`.

## Team and my part

Built in a team at the hackathon. **My part: the backend.** I wrote the ad-slot detection (`hotspot_detector.py`: retention peaks, scene cuts, frame extraction) and the FastAPI service that connects detection and generation (`main.py`).

## Run the backend

Requires Python 3.9+, ffmpeg and yt-dlp, and a Gemini API key for ad generation.

```bash
cd backend
pip install -r requirements.txt
export GEMINI_API_KEY=your_key
cd src && uvicorn main:app --reload --port 8000
```

API docs: http://localhost:8000/docs

The detector also runs on its own:

```bash
cd backend/src
python hotspot_detector.py --video video.mp4 --retention ../sample_retention.csv --output_dir frames/ --top_n 3
```

## Run the Chrome extension

```bash
cd browser-extension
npm install
npm run dev
```

Then open `chrome://extensions`, enable Developer mode, click "Load unpacked" and select `browser-extension/build/chrome-mv3-dev`.

## Stack

Python · FastAPI · OpenCV · SciPy · pandas · Gemini 3.1 Flash Image · Veo 3.1 · yt-dlp · TypeScript · Plasmo
