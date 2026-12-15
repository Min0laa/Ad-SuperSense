# Ad-SuperSense backend

FastAPI service that finds ad slots in a video and generates the ad. See the [main README](../README.md) for how the pipeline works.

| File | Role |
|---|---|
| `src/hotspot_detector.py` | Ad-slot detection: retention peaks (SciPy) matched to scene cuts (OpenCV), frame extraction |
| `src/generate_ad.py` | Ad generation: product compositing with Gemini 3.1 Flash Image, intro and outro clips with Veo 3.1 |
| `src/main.py` | API: `POST /analyze`, `GET /hotspots/{video_id}`, `GET /generate-ad` |
| `sample_retention.csv` | Example retention curve (`timestamp_sec,retention_percentage`) |

## Run

```bash
pip install -r requirements.txt
export GEMINI_API_KEY=your_key
cd src && uvicorn main:app --reload --port 8000
```

Interactive docs: http://localhost:8000/docs
