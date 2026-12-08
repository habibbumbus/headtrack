<img src="docs/assets/headtrack-banner.svg" alt="Headtrack. Upload an MP4, follow tracks, and download an annotated video. Illustration of two people with green tracking boxes." width="100%">

**Follow people through an uploaded video and see their estimated head regions as they move.**

Headtrack combines YOLOv8 person detection with ByteTrack to assign track IDs across frames. Its React interface plays the original MP4 with a synchronized canvas overlay. Each processing run also saves the tracking data and a separate MP4 with boxes and IDs drawn into the frames.

[How it works](#how-it-works) · [Get started](#get-started) · [Try a clip](#try-a-clip) · [API and outputs](#api-and-outputs)

## How it works

```text
Uploaded MP4 → YOLOv8n person detections → ByteTrack IDs → estimated head boxes
                                                             ├─ tracks.json → canvas over original video
                                                             └─ annotated.mp4 → downloadable video
```

| Design choice | How it works |
| --- | --- |
| Person detection and tracking | YOLOv8n detects people. ByteTrack associates detections across sampled frames and assigns an ID to each track. |
| Head-region estimate | The app takes the top 35% of each person box, keeps its width, and clips the result to the frame boundaries. |
| Frame sampling | Inference processes every second frame. The metadata records the source FPS divided by two so sampled track indices stay aligned with playback. |
| Browser overlay | The canvas matches the source video's pixel dimensions. The UI looks up the sampled frame at `floor(currentTime × tracking FPS)`. |
| Per-job compute | The UI defaults to CUDA with half-precision inference. Turning off **Use GPU** selects CPU processing for that job. |

## Get started

**Requirements:** Python 3.12, Node.js 22.12+ on the Node 22 line, npm, and an NVIDIA GPU with a working CUDA-enabled PyTorch installation. The server initializes CUDA at startup, including when you plan to process a clip on the CPU.

Open a terminal for the backend:

```sh
git clone https://github.com/habibbumbus/headtrack.git
cd headtrack/backend
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on Linux, or `.\.venv\Scripts\Activate.ps1` in PowerShell. With the environment active, install CUDA-enabled PyTorch using the command for your system from the [PyTorch installer](https://pytorch.org/get-started/locally/). Then run:

```sh
python -m pip install fastapi uvicorn python-multipart ultralytics opencv-python lap
python -c "import torch; print(torch.cuda.is_available())"
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

The backend dependencies are installed explicitly because the repo has no pinned Python dependency file. The CUDA check should print `True`. Open [the health check](http://localhost:8000/ping) and look for `{"message":"pong"}`.

In a second terminal, from the repository root:

```sh
cd frontend
npm ci
npm run dev -- --host localhost --port 5173 --strictPort
```

Open [http://localhost:5173](http://localhost:5173). The backend allows this exact origin. On a case-sensitive filesystem, change the CSS import in [`frontend/src/App.jsx`](frontend/src/App.jsx) from `./app.css` to `./App.css` in your checkout if Vite reports that the stylesheet cannot be resolved. The checked-in [`run-demo.ps1`](run-demo.ps1) uses absolute paths, so use the commands above for a fresh clone.

## Try a clip

1. Pick a short MP4 with one or two people clearly visible and click **Upload**.
2. Click **Process** and wait for the status to change to **processed**.
3. Play or scrub the original video. The green boxes and IDs follow the sampled tracks.
4. Click **Download annotated** to save the rendered MP4. To inspect the underlying tracks, copy the displayed job ID and open `http://localhost:8000/api/tracks/<job_id>`.

## API and outputs

With the server running, explore the API in [FastAPI's interactive docs](http://localhost:8000/docs).

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/ping` | Check that the backend is running. |
| POST | `/api/upload` | Upload an MP4 in the multipart field `file` and receive a `job_id`. |
| GET | `/api/video/{job_id}` | Serve the original MP4 to the browser player. |
| POST | `/api/process/{job_id}` | Generate both outputs. Pass `?use_gpu=0` to run inference on the CPU. |
| GET | `/api/tracks/{job_id}` | Return the tracking data as JSON. |
| GET | `/api/annotated/{job_id}` | Download the annotated MP4. |

Uploads are stored at `uploads/<job_id>.mp4`. Each run writes both outputs under `runs/<job_id>/`.

| Output | Contents |
| --- | --- |
| `tracks.json` | Video dimensions, sampled FPS and frame count, plus the detections for each sampled frame. |
| `annotated.mp4` | Sampled video frames with track boxes and IDs drawn by OpenCV. |

Each detection contains a ByteTrack `id`, a `bbox` in source-video pixels as `[x1, y1, x2, y2]`, and the **person detector's** confidence in `conf`. Each frame's `f` is a zero-based index in the sampled sequence.

## Find your way around

| Location | Contents |
| --- | --- |
| [`backend/app.py`](backend/app.py) | FastAPI routes, YOLOv8 inference, ByteTrack integration, and OpenCV export. |
| [`frontend/src/App.jsx`](frontend/src/App.jsx) | Upload and process controls, video player, canvas overlay, and download link. |
| [`frontend/package.json`](frontend/package.json) | React, Vite, Axios, and frontend commands. |

## Scope and limitations

- **Head boxes are approximate.** The heuristic depends on the detected person box and can drift with occlusion, cropped bodies, or unusual poses.
- **IDs are tracking labels.** ByteTrack can lose or switch IDs when people overlap or leave the frame.
- **Export timing differs from preview.** The browser plays the original MP4. The export writes every second frame at the source FPS, so it plays at roughly twice the original speed and contains no audio.
