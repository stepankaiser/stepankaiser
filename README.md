# Hey, I'm Stepan

I'm a software engineer in Tallinn, Estonia who can't stop building things. Drones that think for themselves, vintage phones powered by AI, tools that make other tools — if it sounds like a rabbit hole, I'm probably already in it.

Most of my interesting work lives in private repos, but here's the gist of what I'm up to.

---

### What I'm building

**Autonomous drone systems** — My main obsession. I built a full simulation platform where you can hot-swap AI "brains" into drones without touching firmware. ArduPilot SITL for physics, CesiumJS for 3D visualization, and Google Gemini doing the actual thinking — analyzing camera feeds and making flight decisions in real-time. The drone literally sees the world and figures out what to do. No hardcoded logic, just vibes (and MAVLink commands at 10Hz).

**RetroPhone** — Took a 1930s rotary phone, gutted it, stuffed a Raspberry Pi inside, and made it a time machine. Pick up the handset, dial any year from 1900 to 2030, and you'll talk to an era-specific DJ personality powered by ElevenLabs. They'll play you Spotify tracks from that year, tell you the weather, drop historical facts. 14 unique AI voices. It's the most absurd thing I've built and I love it.

**ComfyFlow** — Describe a web app in plain English, and it turns ComfyUI workflows into production React apps. Gemini generates themed UI code, you refine it through chat, then everything gets packaged into a Docker image with GPU support. Full-stack AI app generator, basically.

**Video intelligence platform** — Real-time security monitoring using Gemini Flash/Pro. Analyzes video feeds, distinguishes actual threats from false alarms with human-like reasoning, timestamps everything with confidence scores. Containerized microservice with an admin dashboard.

**LEGO deal sniper** — Because why not. Scrapes Vinted and Tradera, uses Gemini to evaluate listings (spotting clones, fakes, bad deals), and pings me on Telegram when something good shows up. Automated treasure hunting.

---

### Open source stuff

These are public — feel free to poke around:

- **[Game Stream Nexus](https://github.com/stepankaiser/game-stream-nexus)** — Cloud game streaming platform on AWS GameLift Streams. Submit a build, get a streaming link. React + TypeScript + CDK + Step Functions.
- **[ComfyUI Golden Image](https://github.com/stepankaiser/comfy-mvp)** — Multi-user ComfyUI infra with Docker. One admin curates models, everyone else gets instant read-only access. S3 as the source of truth.
- **[Vector Map Creator](https://github.com/stepankaiser/vector-map-creator)** — Browser-based vector map maker with D3.js. Pick a region, style it, export SVG/PNG. Zero dependencies, just open the HTML file.
- **[ccphoto](https://github.com/stepankaiser/ccphoto)** — Bridge your phone camera to Claude Code over the local network.

---

### Tech I reach for

```
Drones & Robotics    ArduPilot · MAVLink · CesiumJS · Gazebo · GStreamer
AI / ML              Google Gemini · ElevenLabs · ComfyUI · Stable Diffusion
Cloud                AWS (CDK, Lambda, S3, GameLift, Step Functions, DynamoDB) · Docker
Frontend             React · TypeScript · Vite · Tailwind · D3.js
Backend              Python · Node.js · FastAPI · REST APIs
Hardware             Raspberry Pi · rotary phones from the 1930s
```

---

Tallinn, Estonia · building weird stuff · always down for a coffee or a beer
