<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0d1117,45:2d1b69,100:8250df&animation=twinkling&section=header&text=Sachin%20Yadav&fontSize=48&fontColor=ffffff&fontAlignY=36&desc=Full-Stack%20Developer%20%C2%B7%20Robotics%20%26%20IoT%20%C2%B7%20Civic%20Tech&descSize=16&descAlignY=56&descColor=d2c4ff" alt="Sachin Yadav, Full-Stack Developer"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3000&pause=1200&color=8957E5&center=true&width=540&height=44&vCenter=true&repeat=true&lines=ships+on+real+hardware.;teaches+ESP32s+to+listen.;turns+complaints+into+priorities.;hackathon+regular." alt="ships on real hardware, teaches ESP32s to listen, turns complaints into priorities"/>

<a href="https://sachin-0.vercel.app"><img src="https://img.shields.io/badge/Portfolio-sachin--0.vercel.app-111827?style=flat-square" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/sachinyadav1121"><img src="https://img.shields.io/badge/LinkedIn-sachinyadav1121-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://github.com/bunnybot1121?tab=followers"><img src="https://img.shields.io/github/followers/bunnybot1121?label=Followers&style=flat-square&logo=github&color=8250df" alt="Followers"/></a>

<br/>

<a href="#featured-work"><img src="https://img.shields.io/badge/Work-8250df?style=flat-square" alt="Work"/></a>
<a href="#how-it-works"><img src="https://img.shields.io/badge/How_it_works-8250df?style=flat-square" alt="How it works"/></a>
<a href="#skills"><img src="https://img.shields.io/badge/Skills-8250df?style=flat-square" alt="Skills"/></a>
<a href="#milestones"><img src="https://img.shields.io/badge/Milestones-8250df?style=flat-square" alt="Milestones"/></a>
<a href="#activity"><img src="https://img.shields.io/badge/Activity-8250df?style=flat-square" alt="Activity"/></a>

</div>

<br/>

I build software that works outside the browser: on real hardware, for real users, and at city scale.
Computer Engineering student at SCOE, Navi Mumbai (University of Mumbai, 2028, CGPA 8.6/10).

```text
$ now
building    BUPI · BUPI Workshop · InkTrail
exploring   a fully offline voice stack (STT · TTS · LLM)
open to     internships · collaborations · hackathon teams
```

<table>
  <tr>
    <td align="center" width="25%"><h2>350–700 ms</h2><sub>voice to hardware latency<br/>BUPI, on a real rig</sub></td>
    <td align="center" width="25%"><h2>145</h2><sub>NLP priority signals<br/>NagarSevak complaint engine</sub></td>
    <td align="center" width="25%"><h2>50k+</h2><sub>Arduino libraries indexed<br/>~5 ms datasheet lookup</sub></td>
    <td align="center" width="25%"><h2>6</h2><sub>stage satellite pipeline<br/>SPECTRA, Landsat 9 → RGB</sub></td>
  </tr>
</table>

---

## Featured work

<table>
<tr>
<td width="50%" valign="top">

### BUPI
AI companion and local-first robot/IoT orchestrator. It tracks emotional state across sessions and uses it to drive behavior, not just tone.

- Safety validator blocks motor commands on unsafe sensor readings
- Runs locally on a laptop GPU, no cloud needed for the robotics path

`Python` `Electron` `Ollama` `CrewAI` `MQTT` `ESP32`

</td>
<td width="50%" valign="top">

### NagarSevak
AI municipal complaint platform for NMMC with citizen, admin and field-worker portals. [Citizen portal →](https://citizenz.vercel.app)

- 145-signal safety-weighted priority engine
- Co-authored research paper, presented at SCOE Avishkar 2025

`NLP` `React` `Vercel`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### SPECTRA
Infrared-to-RGB colorization of Landsat 9 satellite imagery for ISRO BAH 2026 (PS-10).

- Six-stage pipeline with a YOLOv8 validation step

`CLAHE` `ESRGAN` `SegFormer` `Pix2Pix` `YOLOv8`

</td>
<td width="50%" valign="top">

### ReturnFlow AI
Voice-first agent for e-commerce returns and refunds in Hindi, Hinglish and Marathi. Built for the Paytm Build for India hackathon.

- Policy engine, COD-aware flow, UPI refunds, audit ledger

`Next.js` `Groq` `Sarvam AI` `Supabase`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### BugHunt
AI coding mentor that detects the thinking pattern behind a bug, with persistent memory per learner.

`Next.js` `Qwen3-32B` `Hindsight`

</td>
<td width="50%" valign="top">

### EcoTrack
Carbon footprint tracker with zero manual entry, using an OCR + GPS pipeline.

`React` `Node` `Prisma` `PostgreSQL`

</td>
</tr>
</table>

More: [UIVault](https://uivault1121.vercel.app) (41+ UI styles with one-click CSS copy) · BUPI Workshop (virtual robotics &amp; IoT studio) · InkTrail (GPS journeys to illustrated memory pages) · DisasterMap · PLUTO

---

## How it works

<details open>
<summary><b>BUPI: from voice command to hardware, with a safety gate</b></summary>
<br/>

```mermaid
flowchart LR
    V["🎙️ Voice"] --> S["Speech-to-text"]
    S --> R{"Router"}
    R -->|chat| L["Local LLM"]
    R -->|docs| K[("RAG · ChromaDB")]
    R -->|hardware intent| C["CrewAI agents"]
    C --> G{"🛡️ Safety validator"}
    G -->|safe| M["MQTT"] --> E["ESP32 rig"]
    G -.->|unsafe| X["Command blocked"]
```

</details>

<details>
<summary><b>NagarSevak: from complaint to prioritized work order</b></summary>
<br/>

```mermaid
flowchart LR
    A["📱 Citizen complaint"] --> B["NLP engine<br/>145 signals"]
    B --> C["Priority score"]
    C --> D["🖥️ Admin dashboard"]
    D --> E["👷 Field worker portal"]
```

```text
Priority Score = (15 + NLP Signals) × Multipliers
```

</details>

<details>
<summary><b>SPECTRA: infrared to true color in six stages</b></summary>
<br/>

```mermaid
flowchart LR
    A["🛰️ Landsat 9 IR"] --> B["CLAHE<br/>normalize"]
    B --> C["ESRGAN<br/>sharpen"]
    C --> D["SegFormer<br/>segment"]
    D --> E["Pix2Pix GAN<br/>colorize"]
    E --> F["Semantic<br/>color fix"]
    F --> G["YOLOv8<br/>validate"]
```

</details>

---

## Skills

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,js,ts,react,nextjs,nodejs,fastapi,postgres,supabase,arduino&perline=10&theme=dark">
  <img alt="Python, JavaScript, TypeScript, React, Next.js, Node.js, FastAPI, PostgreSQL, Supabase, Arduino" src="https://skillicons.dev/icons?i=py,js,ts,react,nextjs,nodejs,fastapi,postgres,supabase,arduino&perline=10&theme=light">
</picture>

| | |
|---|---|
| **Languages** | Python, JavaScript, TypeScript, SQL |
| **AI / ML** | Ollama, CrewAI, Groq, OpenCV, ChromaDB, Whisper STT |
| **Web** | React, Next.js, Node.js, FastAPI, Supabase, PostgreSQL |
| **Hardware / IoT** | ESP32, Arduino, MQTT, sensor and motor integration |

---

## Milestones

```mermaid
timeline
    title Recognition and research
    2025 : Director of Digital Communications at Rotaract (May 2025 to May 2026)
         : NagarSevak presented at SCOE Avishkar
    2026 : HACKVERSE Top 25 with Team TST
         : HACKHAZARDS 26 Top 100 Achiever
         : SPECTRA built for ISRO BAH 2026 (PS-10)
         : Dark patterns research paper published
```

- **Published:** *Beyond the Guidelines*, a compliance audit of dark patterns in six major Indian social media platforms against CCPA 2023
- **Co-authored:** 145-rule safety-weighted NLP priority framework (NagarSevak)

---

## Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=bunnybot1121&show_icons=true&hide_border=true&theme=transparent&title_color=e6edf3&text_color=9da7b3&icon_color=a371f7&ring_color=a371f7">
  <img height="150" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=bunnybot1121&show_icons=true&hide_border=true&theme=default&title_color=1f2328&text_color=57606a&icon_color=8250df&ring_color=8250df">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=bunnybot1121&layout=compact&hide_border=true&theme=transparent&title_color=e6edf3&text_color=9da7b3">
  <img height="150" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=bunnybot1121&layout=compact&hide_border=true&theme=default&title_color=1f2328&text_color=57606a">
</picture>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=bunnybot1121&hide_border=true&theme=transparent&ring=a371f7&fire=a371f7&currStreakLabel=a371f7&sideLabels=9da7b3&currStreakNum=e6edf3&sideNums=e6edf3&dates=9da7b3">
  <img height="150" alt="Contribution streak" src="https://streak-stats.demolab.com?user=bunnybot1121&hide_border=true&theme=default&ring=8250df&fire=8250df&currStreakLabel=8250df">
</picture>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=bunnybot1121&bg_color=0d1117&color=a371f7&line=8250df&point=ffffff&area=true&area_color=8250df&hide_border=true&custom_title=Contribution%20activity">
  <img alt="Contribution activity graph" width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=bunnybot1121&bg_color=ffffff&color=8250df&line=8250df&point=1f2328&area=true&area_color=8250df&hide_border=true&custom_title=Contribution%20activity">
</picture>

</div>

> [!TIP]
> **Open to** internships, collaborations and hackathon teams in robotics, IoT and civic tech. The fastest way to reach me is [LinkedIn](https://linkedin.com/in/sachinyadav1121).

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=14&duration=3500&pause=2500&color=8957E5&center=true&width=480&height=36&vCenter=true&repeat=true&lines=Thanks+for+stopping+by.;Let's+build+something+real." alt="Thanks for stopping by. Let's build something real."/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:8250df,55:2d1b69,100:0d1117&section=footer&animation=twinkling" alt=""/>

</div>
