# Hi, I'm Hassan

### Computer Vision Engineer · Detection, Tracking & Re-ID · Edge AI

I build computer-vision systems that leave the notebook and run in production: multi-camera tracking on NVIDIA Jetson, broadcast football turned into 3D, engineering drawings turned into graphs, and pose models that score exercise form. I take models from data and training through evaluation to TensorRT/ONNX deployment, and I report honest numbers on real data.

Most recently I was project lead for the computer-vision work on two products at DPI Systems: a 16-camera smart-buffet analytics platform on Jetson AGX Thor, and a P&ID (engineering drawing) digitisation proof of concept.

Based in Rawalpindi, Pakistan. **Open to Computer Vision / AI Engineer roles, on-site or remote.**

[Portfolio](https://hassan-hfk.github.io) · [LinkedIn](https://www.linkedin.com/in/hassanhfk/)

---

## Featured computer-vision work

| Project | What it does | Result |
| --- | --- | --- |
| [FORMA 3D](https://github.com/hassan-hfk/Football_3D_Tactics_Tool) | Broadcast football footage to an interactive 3D tactical replay with per-player SMPL-X body meshes | Full pipeline: detection, tracking, pitch homography, team clustering, 3D pose |
| [Multi-Object Tracking benchmark](https://github.com/hassan-hfk/Multi_Object_Tracking) | Reproducible SoccerNet-Tracking benchmark plus two ID-repair layers for player tracking | HOTA 52.0 → 56.0, IDF1 60.0 → 66.7, ID switches −32 % |
| [Edge buffet analytics](https://github.com/hassan-hfk/edge-buffet-analytics) | Multi-camera detection, tracking and event logic in daily production on NVIDIA Jetson | 16 cameras at ~15 FPS on one Jetson AGX Thor, YOLO11m TensorRT |
| [P&ID symbol detection](https://github.com/hassan-hfk/pnid-symbol-detection-yolo26) | YOLO26s detector for engineering-drawing symbols on PID2Graph | mAP50 0.994 / mAP50-95 0.965 |
| [Exercise form scoring](https://github.com/hassan-hfk/exercise-form-scoring) | Rep counting and form-fault detection for five exercises from a single camera | YOLO11-pose + rules + BiGRU, up to 0.99 AUC |
| [ANPR tolling platform](https://github.com/hassan-hfk/anpr-tolling-platform) | Licence-plate recognition for toll lanes and car parks, end to end | YOLO + OCR ensemble + multi-frame voting, FastAPI + React |

### More computer vision

| Project | What it does |
| --- | --- |
| [Football player-ID pipeline](https://github.com/hassan-hfk/football-player-id-pipeline) | Keeps one ID per player through contacts and cuts: PRTreID re-ID in BoT-SORT, tracklet linking, VLM check |
| [Tray re-identification](https://github.com/hassan-hfk/tray-reid-pairing) | DINOv3 embeddings + physical constraints; auto-pair precision 59.7 % → 91.9 % with a confidence gate |
| [Zero-training food recognition](https://github.com/hassan-hfk/food-kb-retrieval-dinov3-siglip2) | DINOv3 vs SigLIP 2 retrieval over a web-built knowledge base, no training; dish top-1 up to 67 %, category 90 % |
| [SymNet: open-set symbols](https://github.com/hassan-hfk/pnid-symnet-open-set-symbols) | CosFace embeddings that say "unknown" and learn new classes from one example; 99.0 % vs 93.7 % HOG |
| [P&ID pipe-graph extraction](https://github.com/hassan-hfk/pnid-pipe-graph-extraction) | Classical CV to a DEXPI connectivity graph; point F1 92.7, 78.9 vs 62.8 for the best open-source tool |
| [SAM2 Video Tracker](https://github.com/hassan-hfk/SAM2-Video-Tracker) | Track any object from a box or text prompt with SAM 2 + GroundingDINO, export masks and COCO |
| [SiamRPN Webcam Tracker](https://github.com/hassan-hfk/Siamrpn-Webcam-Tracker) | Real-time click-to-track on a live video feed |
| [YOLOv7 selective quantization](https://github.com/hassan-hfk/YOLOv7-Selective-Quantization) | Layer-wise INT8 quantization that keeps accuracy where it matters |

---

## Skills

**Computer vision:** detection, multi-object tracking, re-identification, segmentation, 2D/3D human pose, OCR, homography, metric learning. YOLO (v7 to YOLO26), BoT-SORT, ByteTrack, SAM 2, GroundingDINO, DINOv3, SigLIP 2, PRTreID, TrackEval (HOTA, IDF1).

**Deployment:** TensorRT, ONNX Runtime, INT8 quantization, multi-process pipelines. NVIDIA Jetson (AGX Thor, Orin Nano), Raspberry Pi 5, NXP i.MX 8M Plus NPU.

**ML and data:** PyTorch, BiGRU/LSTM and ST-GCN on sequences, local LLMs and VLMs with Ollama, RAG.

**Software:** Python, OpenCV, FastAPI, Flask, PyQt6, React/Next.js, TypeScript, Docker, Linux.

---

## Drones and robotics

I also build and fly the drones my vision models run on.

| Project | What it does |
| --- | --- |
| [Jetson Orin Nano trackers](https://github.com/hassan-hfk/Jetson_Orin_Nano_Trackers) | On-board detection and click-to-track for a drone companion computer |
| [Autonomous ISR drone](https://github.com/hassan-hfk/Autonomous-ISR-and-Precision-Strike-Drone) | Target re-identification and guidance on an autonomous ISR platform |
| [Illegal-activity detection drone](https://github.com/hassan-hfk/Autonomous-illegal-Activities-Detection-Drone) | Aerial detection model (P 0.98, R 0.94, mAP50 0.97) on an autonomous drone |
| [ArduPilot log analyzer (LLM)](https://github.com/hassan-hfk/Ardupilot-Log-Analyzer-LLM) | Offline flight-log anomaly detection with LLM-written reports |
| [Drone security research](https://github.com/hassan-hfk/Ardupilot-Drone-Security-Research) | MAVLink traffic analysis, DoS proof of concept, Lua geofence |
| [Drone GCS](https://github.com/hassan-hfk/Drone-GCS-) | Ground control station with live video, click-to-track and telemetry |

ArduPilot, PX4, MAVLink, Pixhawk, DroneKit, SITL, PID and visual-servoing control.

---

## Get in touch

The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/hassanhfk/) or the contact form on my [portfolio](https://hassan-hfk.github.io).
