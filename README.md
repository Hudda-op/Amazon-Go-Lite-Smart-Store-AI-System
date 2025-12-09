# Amazon-Go-Lite
Privacy-preserving smart-store demo that detects product pick-up and autogenerates invoices. Built with computer vision (YOLO/DETR), CLIP for product
matching, and an LLM agent for billing.
## Features
- Real-time object detection and tracking
- Hand-interaction detection to infer add/remove from cart
- CLIP-based product matcher and metadata retrieval
- Billing agent that formats invoice using LLM
- Web dashboard for live monitoring and demo
## Quickstart
1. Clone repo
2. Create virtualenv: `python -m venv venv && source venv/bin/activate`
3. Install: `pip install -r requirements.txt`
4. Start backend: `uvicorn server.app:app --reload`
5. Start frontend: `cd web && npm install && npm run dev`
## Demo
See `demo_video_script.md` for the 1-minute demo flow. Record using local screen
+ camera.
## Models
- YOLOv8 (detection) — weights in `models/` or use pre-trained
- CLIP (matching)
## License
MIT
