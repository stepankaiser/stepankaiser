# Hey, I'm Stepan

Software engineer in Tallinn, Estonia. I like building things that probably shouldn't exist — drones that navigate cities using only a single camera, vintage rotary phones that time-travel, bots that snipe underpriced LEGO on secondhand markets. You know, normal stuff.

Most of my work lives in private repos, but here's what I'm up to.

---

### Autonomous drones

This is the big one. I built a simulation platform where you can hot-swap AI "brains" into drones like plugins — swap the thinking, keep the physics. ArduPilot SITL handles the flight model, CesiumJS renders the 3D world, and a deterministic safety envelope sits between every brain and the actual drone. No matter how creative the AI gets, it physically cannot break the safety layer — hard velocity caps, geofence enforcement, auto-hover on brain crash. Pure math, no negotiation.

The wildest brain so far does **monocular autonomous navigation** — flying through urban terrain with nothing but a single camera. SegFormer for semantic segmentation, DPT for depth estimation, ORB features + essential matrix decomposition for visual odometry, and a neural depth scaler that fixes the classic monocular scale drift problem. No GPS, no LiDAR, no RTK. Just one lens and some math.

I also have a separate drone that uses **Gemini vision to race through gates** — it sees the gate, reasons about where it is, and servos toward it at 10Hz. The prompt engineering for getting structured bounding boxes out of a multimodal LLM at that speed was... an experience.

There's a **swarm command center** too — multi-drone control with a military-aesthetic React UI, drag-drop widget layout, Cesium 3D map, and natural language commands ("fly north 100m at 10 m/s" just works).

### RetroPhone

Took a 1930s rotary phone, gutted it, stuffed in a Raspberry Pi. Pick up the handset, dial any year from 1900 to 2030, and an era-specific DJ answers — powered by ElevenLabs conversational AI with 14 hand-crafted personas.

Some highlights: the 1960s DJ broadcasts from a pirate radio ship in international waters ("Broadcasting from international waters, baby!"). The 1980s DJ is Thunder Mike on POWER-RET FM ("TOTALLY RADICAL!" — voice modeled after a wrestling announcer). The 2020 DJ does a podcast-style show and says "no cap" unironically.

Each DJ genuinely lives in their year. They don't know about future events. The 1950s guy can't mention the Beatles. They pull real Spotify tracks from their era, drop actual weather and historical facts, and remember your previous calls. When you dial to a different decade, the current DJ signs off and hands over.

It's the most absurd thing I've built and probably my favorite.

### ComfyFlow

Describe a web app in plain English and it turns your ComfyUI workflow into a production React app. Gemini analyzes the workflow graph, figures out user-facing inputs, generates themed React + Tailwind code with streaming progress, and lets you refine through chat. Upload a design mockup and it'll match the visual style. When you're happy, it packages everything — app, workflow, ComfyUI, models — into a self-contained Docker image with GPU support.

9 built-in themes. Midnight Indigo is my favorite.

### Video intelligence

Real-time security monitoring microservice. Gemini Flash/Pro analyzes video feeds and reasons about what it sees — distinguishing actual threats from false alarms, timestamping detections with confidence scores. Admin dashboard for model tuning. Containerized, scalable.

### LEGO deal sniper

Scrapes Vinted and Tradera for LEGO listings. Gemini Vision analyzes the photos — identifies individual minifigures (down to specific Clone Trooper helmet paint jobs), spots clones and fakes, estimates BrickLink resale value per item, and calculates ROI after platform fees, shipping, and your own time at EUR 10/hour. Pings me on Telegram when something's a genuine deal. Ratings: HOT (50%+ ROI), GOOD (30%+), or SKIP.

It accounts for effort: 5 minutes per identifiable item + 30 minutes per kg of unsorted bulk. I respect my own time, apparently.

### Trip-to-Map

Paste a travel itinerary in any language, AI extracts the locations, plots them on Google Maps, generates multi-stop routes, exports KML. Shareable links. Runs on Cloud Run free tier because I'm not made of money.

---

### Open source

Feel free to poke around:

- **[Game Stream Nexus](https://github.com/stepankaiser/game-stream-nexus)** — Cloud game streaming on AWS GameLift Streams. Submit a build, get a streaming link. React + TS + CDK + Step Functions.
- **[ComfyUI Golden Image](https://github.com/stepankaiser/comfy-mvp)** — Multi-user ComfyUI infra. One admin curates the environment, everyone else gets instant read-only access. Docker + S3.
- **[Vector Map Creator](https://github.com/stepankaiser/vector-map-creator)** — Vector map maker with D3.js. Zero dependencies, just open the HTML.
- **[ccphoto](https://github.com/stepankaiser/ccphoto)** — Bridge your phone camera to Claude Code over local network.

---

### Tech I reach for

```
Drones         ArduPilot · MAVLink · CesiumJS · Gazebo · GStreamer
Vision         SegFormer · DPT · OpenCV · ORB · PyTorch
AI             Gemini · ElevenLabs · ComfyUI · Stable Diffusion
Cloud          AWS (CDK, Lambda, S3, GameLift, Step Functions) · Docker
Frontend       React · TypeScript · Vite · Tailwind · D3.js
Backend        Python · FastAPI · Node.js
Hardware       Raspberry Pi · rotary phones (1930s vintage)
```

---

Tallinn, Estonia · building weird stuff · always down for coffee or a beer
