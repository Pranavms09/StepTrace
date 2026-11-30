# StepTrace: Video-to-Bench Repair Guide

> Turn any repair video into a hands-free guide that points at the exact part on **your** device.

**Event:** [Build with Gemini: Pune Metro Edition](https://www.kaggle.com/competitions/build-with-gemini-pune-metro-edition) by GDG Pune
**Theme:** Local Business and Creator Tools
**Built with:** Gemini API · Google AI Studio · Google Cloud Run

> **Status:** Idea stage. The prototype will be built live on the Pune Metro on **5 December 2026**, as the hackathon rules require. This README describes the planned design, and will be updated with the live link and setup details after the build.

---

## Table of contents

1. [The problem](#the-problem)
2. [Our solution](#our-solution)
3. [How it works](#how-it-works)
4. [User workflow](#user-workflow)
5. [System architecture](#system-architecture)
6. [Gemini pipeline](#gemini-pipeline)
7. [Guide data format](#guide-data-format)
8. [Tech stack](#tech-stack)
9. [Project structure](#project-structure)
10. [Getting started](#getting-started)
11. [Deploy to Cloud Run](#deploy-to-cloud-run)
12. [Build-day plan](#build-day-plan)
13. [Roadmap](#roadmap)
14. [Team](#team)

---

## The problem

Small repair shops in Pune fix phones, laptops, mixer grinders and ceiling fans, and new apprentices learn mostly from YouTube. But **the person in the video has their device, and you have yours.**

- You pause and rewind again and again.
- You can't tell which of six identical screws they meant.
- Your hands are busy, so you can't scroll or tap.
- One mistake on a customer's device costs the shop money and trust.

## Our solution

StepTrace takes any repair tutorial video and turns it into a step-by-step guide that **highlights the correct part on the real device** using the phone camera, and **talks the technician through each step**.

No manuals. No CAD files. **If someone filmed it, StepTrace can guide it.**

| Who it's for | What they get |
| --- | --- |
| Apprentice technicians | Clear steps and the exact part shown on the real device |
| Repair shop owners | Faster training, fewer damaged devices, reusable guides for the team |
| Freelance repairers | Confidence on models they've never opened |

---

## How it works

StepTrace works in four stages:

| Stage | What happens | Gemini capability |
| --- | --- | --- |
| 1. **Watch** | Gemini watches the tutorial and writes each step, picks before and after frames, and draws boxes around every part a step touches | Video understanding, object detection |
| 2. **Verify** | A second Gemini pass checks every box and removes wrong ones | Visual reasoning |
| 3. **Find** | The technician snaps a photo of their device; Gemini matches it to the video frame and highlights the correct part | Image comparison, spatial reasoning |
| 4. **Talk** | Each step is read aloud; the user asks questions or says "Done" to move on | Multilingual reasoning, browser speech |

---

## User workflow

```mermaid
flowchart LR
    A[Paste video link] --> B[Watch<br/>Gemini pass 1]
    B --> C[Verify<br/>Gemini pass 2]
    C --> D[Show step<br/>text + before frame]
    D --> E[Snap photo<br/>of the device]
    E --> F{Part matched?}
    F -- yes --> G[Highlight part<br/>read step aloud]
    F -- no: move camera --> E
    G --> H[User says Done]
    H --> I{More steps?}
    I -- yes --> D
    I -- no --> J[Save guide<br/>for the shop team]

    style G fill:#e3f0ff,stroke:#2b7de9,stroke-width:2px
```

The technician touches the screen only twice: once to paste the link, once per step to snap a photo. Everything else is voice.

---

## System architecture

```mermaid
flowchart LR
    subgraph Phone["Phone browser"]
        UI[Step viewer]
        CAM[Camera snapshot]
        VOICE[Voice in and out]
    end

    subgraph Run["Google Cloud Run"]
        GUIDE["/api/guide<br/>Watch + Verify"]
        FIND["/api/find<br/>match photo to frame"]
        ASK["/api/ask<br/>answer questions"]
        STORE[(Saved guides)]
    end

    subgraph Gemini["Gemini API"]
        VID[Video understanding]
        VER[Verification pass]
        CMP[Image comparison]
        RSN[Reasoning]
    end

    YT[YouTube tutorial] -.read by URL.-> VID

    UI -- HTTPS --> GUIDE
    CAM -- HTTPS --> FIND
    VOICE -- HTTPS --> ASK

    GUIDE --> VID
    GUIDE --> VER
    GUIDE --> STORE
    FIND --> CMP
    ASK --> RSN

    style CMP fill:#e3f0ff,stroke:#2b7de9,stroke-width:2px
```

- **Phone browser:** a web app, so there is nothing to install. Judges can open the Cloud Run URL on any phone.
- **Cloud Run service:** holds the Gemini API key (never sent to the browser), calls Gemini and stores guides.
- **Gemini API:** does all the AI work and returns structured JSON.

---

## Gemini pipeline

```mermaid
sequenceDiagram
    autonumber
    participant P as Phone browser
    participant R as Cloud Run
    participant G as Gemini API

    rect rgb(245, 245, 245)
    Note over P,G: Build the guide
    P->>R: video link
    R->>G: Pass 1: steps, frames, boxes (JSON)
    G-->>R: draft guide
    R->>G: Pass 2: check each box on its frame
    G-->>R: verified guide, wrong boxes removed
    R-->>P: guide with steps and frames
    end

    rect rgb(227, 240, 255)
    Note over P,G: Find the part (each step)
    P->>R: device photo + step number
    R->>G: compare photo with before frame
    G-->>R: part box on photo, or "not sure"
    R-->>P: highlighted part, read aloud
    end
```

**Why two passes?** One wrong box could send a technician to the wrong screw. The first pass is a student writing an exam; the second pass is the teacher marking it before anyone sees it.

**How identical parts are told apart:** Gemini uses the part's position and its neighbours in the before frame, not just its shape. If it isn't confident, it says "not sure" and asks for a new photo instead of guessing.

---

## Guide data format

Every Gemini call returns structured JSON. A planned shape for one step:

```json
{
  "step": 3,
  "instruction": "Remove the four screws holding the RAM cover.",
  "tools": ["Phillips #0 screwdriver"],
  "before_time": "01:42",
  "after_time": "01:58",
  "parts": [
    { "name": "RAM cover screw, top left", "box": [212, 340, 236, 368] }
  ]
}
```

Boxes use Gemini's `[ymin, xmin, ymax, xmax]` format, normalised to 0–1000.

---

## Tech stack

| Layer | Planned technology |
| --- | --- |
| Front end | Web app generated in Google AI Studio Build (React) |
| Camera | Browser camera API (`getUserMedia`) |
| Voice | Browser Web Speech API (speech in and out) |
| Back end | Node.js server in a container |
| AI | Gemini API with structured JSON output |
| Hosting | Google Cloud Run (public URL) |
| Build tools | Google AI Studio or Antigravity |

---

## Project structure

Planned layout (will be finalised on build day):

```
steptrace/
├── src/
│   ├── components/
│   │   ├── VideoInput.tsx      # paste a tutorial link
│   │   ├── StepViewer.tsx      # step text + before/after frames
│   │   ├── CameraFinder.tsx    # snapshot + box overlay
│   │   └── VoiceControl.tsx    # read aloud, listen for "Done"
│   └── App.tsx
├── server/
│   ├── index.js                # /api/guide, /api/find, /api/ask
│   └── prompts/
│       ├── watch.txt           # Gemini pass 1 prompt
│       ├── verify.txt          # Gemini pass 2 prompt
│       └── find.txt            # part-matching prompt
├── Dockerfile
├── package.json
└── README.md
```

---

## Getting started

> These steps will be confirmed after the build on 5 December.

**Requirements:** Node.js 20+, a Gemini API key from [Google AI Studio](https://aistudio.google.com/).

```bash
git clone https://github.com/<your-username>/steptrace.git && cd steptrace
npm install
GEMINI_API_KEY=your_key_here npm run dev
```

Open `http://localhost:8080` on your laptop, or the same address with your laptop's IP on your phone.

---

## Deploy to Cloud Run

Three commands, from the project folder:

```bash
gcloud config set project YOUR_PROJECT_ID && gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com
gcloud run deploy steptrace --source . --region asia-south1 --allow-unauthenticated --set-env-vars GEMINI_API_KEY=your_key_here
gcloud run services describe steptrace --region asia-south1 --format "value(status.url)"
```

The last command prints the public URL to share with judges. Keep the service running until judging ends.

> For anything beyond the demo, store the key in Secret Manager instead of an environment variable.

---

## Build-day plan

The build happens on the Pink Line, Civil Court → Maan (Hinjewadi) and back, with about two hours of build time.

```mermaid
gantt
    title Metro build day, 5 December 2026
    dateFormat HH:mm
    axisFormat %H:%M
    section Build on the train
    App shell in AI Studio, API key      :a1, 10:30, 30m
    Watch pass (steps + boxes)           :a2, after a1, 30m
    Verify pass + step viewer            :a3, after a2, 30m
    Find part (snapshot + overlay)       :a4, after a3, 30m
    Voice (read aloud, "Done")           :a5, after a4, 20m
    Deploy to Cloud Run, test on phone   :a6, after a5, 10m
    section Metro Bhavan
    Lunch                                :b1, 13:15, 45m
    Final submission + judging           :b2, 14:00, 2h
```

| Scope | Features |
| --- | --- |
| **Must build** | Watch, Verify, step viewer, Find part, Cloud Run URL |
| **Should build** | Voice read-out and "Done", saved guides list |
| **Later** | Hindi and Marathi voice, confidence score per box, offline mode |

---

## Roadmap

- [ ] Hindi and Marathi voice guidance
- [ ] Confidence score on every box ("not sure, move the camera")
- [ ] Shared guide library across repair shops in a city
- [ ] More device types: two-wheelers, home appliances
- [ ] Accuracy dashboard: correct boxes before vs. after the verify pass

---

## Team

| Name | Role |
| --- | --- |
| Pranav Suryawanshi | _to be filled_ |
| Roshani Singh | _to be filled_ |

---

## Links

- **Live app:** _added on 5 December_
- **Demo video:** _added on 5 December_
- **Kaggle writeup:** [StepTrace: Video-to-Bench Repair Guide](https://www.kaggle.com/competitions/build-with-gemini-pune-metro-edition/writeups/steptrace-video-to-bench-repair-guide)

Built for **#BuildwithGemini** with GDG Pune.
