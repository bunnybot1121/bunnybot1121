<div align="center">

<img src="./assets/name-orbit(1).svg" alt="Sachin Yadav, Full-Stack Developer, Robotics and IoT, Civic Tech. Three rovers and a drone patrol around his name while LiDAR, IMU, sonar, gas sensor and LCD report over an MQTT bus." width="100%"/>

<p>
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3000&pause=1200&color=8957E5&center=true&width=540&height=44&vCenter=true&repeat=true&lines=ships+on+real+hardware.;teaches+ESP32s+to+listen.;turns+complaints+into+priorities.;hackathon+regular." alt="ships on real hardware, teaches ESP32s to listen, turns complaints into priorities"/>
</p>

<p>
<a href="https://sachin-0.vercel.app"><img src="https://img.shields.io/badge/Portfolio-sachin--0.vercel.app-111827?style=flat-square" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/sachinyadav1121"><img src="https://img.shields.io/badge/LinkedIn-sachinyadav1121-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

</div>

I build software that works outside the browser: on real hardware, for real users, and at city scale.
Computer Engineering at SCOE, Navi Mumbai (University of Mumbai, 2028, CGPA 8.6/10).

> [!NOTE]
> **Open to** internships, collaborations and hackathon teams in robotics, IoT and civic tech.
> **Looking for:** teams where software meets hardware: embedded, robotics or applied AI.

```text
$ now
building    BUPI, a local-first AI companion and robot brain
            BUPI Workshop, a virtual robotics and IoT studio
            InkTrail, GPS journeys turned into sketchbook pages
exploring   hive-mind coordination across ESP32 bots
            a fully offline voice stack (STT, TTS, LLM)
```

<table>
  <tr>
    <td align="center" width="25%"><h2>350–700 ms</h2><sub>voice to hardware<br/>BUPI, real ESP32 rig</sub></td>
    <td align="center" width="25%"><h2>145</h2><sub>NLP priority signals<br/>NagarSevak engine</sub></td>
    <td align="center" width="25%"><h2>50k+</h2><sub>Arduino libraries indexed<br/>~5 ms lookup</sub></td>
    <td align="center" width="25%"><h2>6</h2><sub>stage satellite pipeline<br/>SPECTRA, Landsat 9</sub></td>
  </tr>
</table>

---

## Robotics corner

I'm a robotics nerd at heart. Most of what I build ends with a motor spinning, a sensor reading, or a command being *refused* because it wasn't safe.

<p align="center">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2600&pause=900&color=8957E5&center=true&width=460&height=34&vCenter=true&repeat=true&lines=%3E+booting+rig...;%3E+esp32%3A+online;%3E+mqtt%3A+connected;%3E+gas+sensor%3A+nominal;%3E+safety+gate%3A+armed;%3E+awaiting+voice+command_" alt="Boot log: rig online, MQTT connected, safety gate armed"/>
</p>

**My rig:** ESP32 · TB6612 motor driver · MPU6050 IMU · HC-SR04 ultrasonic · MQ-2 gas sensor · 16x2 LCD, all on a PVC sunboard deck.

<sub>**The banner at the top is the lab in miniature (illustrative).** Three rovers and a drone share one MQTT bus. LiDAR, IMU, HC-SR04, MQ-2 and a 16x2 LCD report in, and when the gas level spikes the safety gate flips to <code>cmd blocked</code>, like it does on the real rig.</sub>

### What I explore

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#8250df','primaryTextColor':'#ffffff','primaryBorderColor':'#6639ba','lineColor':'#8b949e','secondaryColor':'#a371f7','tertiaryColor':'#ffffff'}}}%%
mindmap
  root((Chintu))
    Robotics
      ESP32 rigs
      Sensors and IMU
      Safety gates
    AI and agents
      Local LLMs
      Voice agents
      CrewAI swarms
    Civic tech
      NagarSevak
      Dark patterns research
    Creative dev
      UIVault
      InkTrail
```

<details>
<summary><b>🤖 Meet the test rig</b> (interactive 3D model, drag to rotate)</summary>
<br/>

*A simplified model: two drive wheels, front caster, ESP32 deck, ultrasonic eyes and antenna.*

```stl
solid rig
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex -60.00 -40.00 8.00
      vertex -60.00 -40.00 16.00
      vertex -60.00 40.00 16.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex -60.00 -40.00 8.00
      vertex -60.00 40.00 16.00
      vertex -60.00 40.00 8.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 60.00 -40.00 8.00
      vertex 60.00 40.00 8.00
      vertex 60.00 40.00 16.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 60.00 -40.00 8.00
      vertex 60.00 40.00 16.00
      vertex 60.00 -40.00 16.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex -60.00 -40.00 8.00
      vertex 60.00 -40.00 8.00
      vertex 60.00 -40.00 16.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex -60.00 -40.00 8.00
      vertex 60.00 -40.00 16.00
      vertex -60.00 -40.00 16.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex -60.00 40.00 8.00
      vertex -60.00 40.00 16.00
      vertex 60.00 40.00 16.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex -60.00 40.00 8.00
      vertex 60.00 40.00 16.00
      vertex 60.00 40.00 8.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex -60.00 -40.00 8.00
      vertex -60.00 40.00 8.00
      vertex 60.00 40.00 8.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex -60.00 -40.00 8.00
      vertex 60.00 40.00 8.00
      vertex 60.00 -40.00 8.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex -60.00 -40.00 16.00
      vertex 60.00 -40.00 16.00
      vertex 60.00 40.00 16.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex -60.00 -40.00 16.00
      vertex 60.00 40.00 16.00
      vertex -60.00 40.00 16.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex -30.00 -18.00 16.00
      vertex -30.00 -18.00 20.00
      vertex -30.00 18.00 20.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex -30.00 -18.00 16.00
      vertex -30.00 18.00 20.00
      vertex -30.00 18.00 16.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 20.00 -18.00 16.00
      vertex 20.00 18.00 16.00
      vertex 20.00 18.00 20.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 20.00 -18.00 16.00
      vertex 20.00 18.00 20.00
      vertex 20.00 -18.00 20.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex -30.00 -18.00 16.00
      vertex 20.00 -18.00 16.00
      vertex 20.00 -18.00 20.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex -30.00 -18.00 16.00
      vertex 20.00 -18.00 20.00
      vertex -30.00 -18.00 20.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex -30.00 18.00 16.00
      vertex -30.00 18.00 20.00
      vertex 20.00 18.00 20.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex -30.00 18.00 16.00
      vertex 20.00 18.00 20.00
      vertex 20.00 18.00 16.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex -30.00 -18.00 16.00
      vertex -30.00 18.00 16.00
      vertex 20.00 18.00 16.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex -30.00 -18.00 16.00
      vertex 20.00 18.00 16.00
      vertex 20.00 -18.00 16.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex -30.00 -18.00 20.00
      vertex 20.00 -18.00 20.00
      vertex 20.00 18.00 20.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex -30.00 -18.00 20.00
      vertex 20.00 18.00 20.00
      vertex -30.00 18.00 20.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex 60.00 -26.00 12.00
      vertex 60.00 -26.00 28.00
      vertex 60.00 -10.00 28.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex 60.00 -26.00 12.00
      vertex 60.00 -10.00 28.00
      vertex 60.00 -10.00 12.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 70.00 -26.00 12.00
      vertex 70.00 -10.00 12.00
      vertex 70.00 -10.00 28.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 70.00 -26.00 12.00
      vertex 70.00 -10.00 28.00
      vertex 70.00 -26.00 28.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex 60.00 -26.00 12.00
      vertex 70.00 -26.00 12.00
      vertex 70.00 -26.00 28.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex 60.00 -26.00 12.00
      vertex 70.00 -26.00 28.00
      vertex 60.00 -26.00 28.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex 60.00 -10.00 12.00
      vertex 60.00 -10.00 28.00
      vertex 70.00 -10.00 28.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex 60.00 -10.00 12.00
      vertex 70.00 -10.00 28.00
      vertex 70.00 -10.00 12.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex 60.00 -26.00 12.00
      vertex 60.00 -10.00 12.00
      vertex 70.00 -10.00 12.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex 60.00 -26.00 12.00
      vertex 70.00 -10.00 12.00
      vertex 70.00 -26.00 12.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex 60.00 -26.00 28.00
      vertex 70.00 -26.00 28.00
      vertex 70.00 -10.00 28.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex 60.00 -26.00 28.00
      vertex 70.00 -10.00 28.00
      vertex 60.00 -10.00 28.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex 60.00 10.00 12.00
      vertex 60.00 10.00 28.00
      vertex 60.00 26.00 28.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex 60.00 10.00 12.00
      vertex 60.00 26.00 28.00
      vertex 60.00 26.00 12.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 70.00 10.00 12.00
      vertex 70.00 26.00 12.00
      vertex 70.00 26.00 28.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 70.00 10.00 12.00
      vertex 70.00 26.00 28.00
      vertex 70.00 10.00 28.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex 60.00 10.00 12.00
      vertex 70.00 10.00 12.00
      vertex 70.00 10.00 28.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex 60.00 10.00 12.00
      vertex 70.00 10.00 28.00
      vertex 60.00 10.00 28.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex 60.00 26.00 12.00
      vertex 60.00 26.00 28.00
      vertex 70.00 26.00 28.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex 60.00 26.00 12.00
      vertex 70.00 26.00 28.00
      vertex 70.00 26.00 12.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex 60.00 10.00 12.00
      vertex 60.00 26.00 12.00
      vertex 70.00 26.00 12.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex 60.00 10.00 12.00
      vertex 70.00 26.00 12.00
      vertex 70.00 10.00 12.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex 60.00 10.00 28.00
      vertex 70.00 10.00 28.00
      vertex 70.00 26.00 28.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex 60.00 10.00 28.00
      vertex 70.00 26.00 28.00
      vertex 60.00 26.00 28.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex -50.00 -2.00 16.00
      vertex -50.00 -2.00 50.00
      vertex -50.00 2.00 50.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex -50.00 -2.00 16.00
      vertex -50.00 2.00 50.00
      vertex -50.00 2.00 16.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex -46.00 -2.00 16.00
      vertex -46.00 2.00 16.00
      vertex -46.00 2.00 50.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex -46.00 -2.00 16.00
      vertex -46.00 2.00 50.00
      vertex -46.00 -2.00 50.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex -50.00 -2.00 16.00
      vertex -46.00 -2.00 16.00
      vertex -46.00 -2.00 50.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex -50.00 -2.00 16.00
      vertex -46.00 -2.00 50.00
      vertex -50.00 -2.00 50.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex -50.00 2.00 16.00
      vertex -50.00 2.00 50.00
      vertex -46.00 2.00 50.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex -50.00 2.00 16.00
      vertex -46.00 2.00 50.00
      vertex -46.00 2.00 16.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex -50.00 -2.00 16.00
      vertex -50.00 2.00 16.00
      vertex -46.00 2.00 16.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex -50.00 -2.00 16.00
      vertex -46.00 2.00 16.00
      vertex -46.00 -2.00 16.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex -50.00 -2.00 50.00
      vertex -46.00 -2.00 50.00
      vertex -46.00 2.00 50.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex -50.00 -2.00 50.00
      vertex -46.00 2.00 50.00
      vertex -50.00 2.00 50.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex -52.00 -4.00 50.00
      vertex -52.00 -4.00 56.00
      vertex -52.00 4.00 56.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex -52.00 -4.00 50.00
      vertex -52.00 4.00 56.00
      vertex -52.00 4.00 50.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex -44.00 -4.00 50.00
      vertex -44.00 4.00 50.00
      vertex -44.00 4.00 56.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex -44.00 -4.00 50.00
      vertex -44.00 4.00 56.00
      vertex -44.00 -4.00 56.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex -52.00 -4.00 50.00
      vertex -44.00 -4.00 50.00
      vertex -44.00 -4.00 56.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex -52.00 -4.00 50.00
      vertex -44.00 -4.00 56.00
      vertex -52.00 -4.00 56.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex -52.00 4.00 50.00
      vertex -52.00 4.00 56.00
      vertex -44.00 4.00 56.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex -52.00 4.00 50.00
      vertex -44.00 4.00 56.00
      vertex -44.00 4.00 50.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex -52.00 -4.00 50.00
      vertex -52.00 4.00 50.00
      vertex -44.00 4.00 50.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex -52.00 -4.00 50.00
      vertex -44.00 4.00 50.00
      vertex -44.00 -4.00 50.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex -52.00 -4.00 56.00
      vertex -44.00 -4.00 56.00
      vertex -44.00 4.00 56.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex -52.00 -4.00 56.00
      vertex -44.00 4.00 56.00
      vertex -52.00 4.00 56.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex 48.00 -4.00 0.00
      vertex 48.00 -4.00 8.00
      vertex 48.00 4.00 8.00
    endloop
  endfacet
  facet normal -1.0000 0.0000 0.0000
    outer loop
      vertex 48.00 -4.00 0.00
      vertex 48.00 4.00 8.00
      vertex 48.00 4.00 0.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 56.00 -4.00 0.00
      vertex 56.00 4.00 0.00
      vertex 56.00 4.00 8.00
    endloop
  endfacet
  facet normal 1.0000 0.0000 0.0000
    outer loop
      vertex 56.00 -4.00 0.00
      vertex 56.00 4.00 8.00
      vertex 56.00 -4.00 8.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex 48.00 -4.00 0.00
      vertex 56.00 -4.00 0.00
      vertex 56.00 -4.00 8.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 0.0000
    outer loop
      vertex 48.00 -4.00 0.00
      vertex 56.00 -4.00 8.00
      vertex 48.00 -4.00 8.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex 48.00 4.00 0.00
      vertex 48.00 4.00 8.00
      vertex 56.00 4.00 8.00
    endloop
  endfacet
  facet normal 0.0000 1.0000 0.0000
    outer loop
      vertex 48.00 4.00 0.00
      vertex 56.00 4.00 8.00
      vertex 56.00 4.00 0.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex 48.00 -4.00 0.00
      vertex 48.00 4.00 0.00
      vertex 56.00 4.00 0.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 -1.0000
    outer loop
      vertex 48.00 -4.00 0.00
      vertex 56.00 4.00 0.00
      vertex 56.00 -4.00 0.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex 48.00 -4.00 8.00
      vertex 56.00 -4.00 8.00
      vertex 56.00 4.00 8.00
    endloop
  endfacet
  facet normal 0.0000 0.0000 1.0000
    outer loop
      vertex 48.00 -4.00 8.00
      vertex 56.00 4.00 8.00
      vertex 48.00 4.00 8.00
    endloop
  endfacet
  facet normal 0.9239 -0.0000 0.3827
    outer loop
      vertex -8.00 -52.00 22.00
      vertex -14.44 -42.00 37.56
      vertex -14.44 -52.00 37.56
    endloop
  endfacet
  facet normal 0.9239 -0.0000 0.3827
    outer loop
      vertex -8.00 -52.00 22.00
      vertex -8.00 -42.00 22.00
      vertex -14.44 -42.00 37.56
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 -52.00 22.00
      vertex -8.00 -52.00 22.00
      vertex -14.44 -52.00 37.56
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 -42.00 22.00
      vertex -14.44 -42.00 37.56
      vertex -8.00 -42.00 22.00
    endloop
  endfacet
  facet normal 0.3827 -0.0000 0.9239
    outer loop
      vertex -14.44 -52.00 37.56
      vertex -30.00 -42.00 44.00
      vertex -30.00 -52.00 44.00
    endloop
  endfacet
  facet normal 0.3827 -0.0000 0.9239
    outer loop
      vertex -14.44 -52.00 37.56
      vertex -14.44 -42.00 37.56
      vertex -30.00 -42.00 44.00
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 -52.00 22.00
      vertex -14.44 -52.00 37.56
      vertex -30.00 -52.00 44.00
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 -42.00 22.00
      vertex -30.00 -42.00 44.00
      vertex -14.44 -42.00 37.56
    endloop
  endfacet
  facet normal -0.3827 -0.0000 0.9239
    outer loop
      vertex -30.00 -52.00 44.00
      vertex -45.56 -42.00 37.56
      vertex -45.56 -52.00 37.56
    endloop
  endfacet
  facet normal -0.3827 -0.0000 0.9239
    outer loop
      vertex -30.00 -52.00 44.00
      vertex -30.00 -42.00 44.00
      vertex -45.56 -42.00 37.56
    endloop
  endfacet
  facet normal -0.0000 -1.0000 0.0000
    outer loop
      vertex -30.00 -52.00 22.00
      vertex -30.00 -52.00 44.00
      vertex -45.56 -52.00 37.56
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 -42.00 22.00
      vertex -45.56 -42.00 37.56
      vertex -30.00 -42.00 44.00
    endloop
  endfacet
  facet normal -0.9239 -0.0000 0.3827
    outer loop
      vertex -45.56 -52.00 37.56
      vertex -52.00 -42.00 22.00
      vertex -52.00 -52.00 22.00
    endloop
  endfacet
  facet normal -0.9239 -0.0000 0.3827
    outer loop
      vertex -45.56 -52.00 37.56
      vertex -45.56 -42.00 37.56
      vertex -52.00 -42.00 22.00
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 -52.00 22.00
      vertex -45.56 -52.00 37.56
      vertex -52.00 -52.00 22.00
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 -42.00 22.00
      vertex -52.00 -42.00 22.00
      vertex -45.56 -42.00 37.56
    endloop
  endfacet
  facet normal -0.9239 -0.0000 -0.3827
    outer loop
      vertex -52.00 -52.00 22.00
      vertex -45.56 -42.00 6.44
      vertex -45.56 -52.00 6.44
    endloop
  endfacet
  facet normal -0.9239 0.0000 -0.3827
    outer loop
      vertex -52.00 -52.00 22.00
      vertex -52.00 -42.00 22.00
      vertex -45.56 -42.00 6.44
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 -52.00 22.00
      vertex -52.00 -52.00 22.00
      vertex -45.56 -52.00 6.44
    endloop
  endfacet
  facet normal 0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 -42.00 22.00
      vertex -45.56 -42.00 6.44
      vertex -52.00 -42.00 22.00
    endloop
  endfacet
  facet normal -0.3827 -0.0000 -0.9239
    outer loop
      vertex -45.56 -52.00 6.44
      vertex -30.00 -42.00 0.00
      vertex -30.00 -52.00 0.00
    endloop
  endfacet
  facet normal -0.3827 0.0000 -0.9239
    outer loop
      vertex -45.56 -52.00 6.44
      vertex -45.56 -42.00 6.44
      vertex -30.00 -42.00 0.00
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 -52.00 22.00
      vertex -45.56 -52.00 6.44
      vertex -30.00 -52.00 0.00
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 -42.00 22.00
      vertex -30.00 -42.00 0.00
      vertex -45.56 -42.00 6.44
    endloop
  endfacet
  facet normal 0.3827 -0.0000 -0.9239
    outer loop
      vertex -30.00 -52.00 0.00
      vertex -14.44 -42.00 6.44
      vertex -14.44 -52.00 6.44
    endloop
  endfacet
  facet normal 0.3827 -0.0000 -0.9239
    outer loop
      vertex -30.00 -52.00 0.00
      vertex -30.00 -42.00 0.00
      vertex -14.44 -42.00 6.44
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 -52.00 22.00
      vertex -30.00 -52.00 0.00
      vertex -14.44 -52.00 6.44
    endloop
  endfacet
  facet normal -0.0000 1.0000 0.0000
    outer loop
      vertex -30.00 -42.00 22.00
      vertex -14.44 -42.00 6.44
      vertex -30.00 -42.00 0.00
    endloop
  endfacet
  facet normal 0.9239 -0.0000 -0.3827
    outer loop
      vertex -14.44 -52.00 6.44
      vertex -8.00 -42.00 22.00
      vertex -8.00 -52.00 22.00
    endloop
  endfacet
  facet normal 0.9239 -0.0000 -0.3827
    outer loop
      vertex -14.44 -52.00 6.44
      vertex -14.44 -42.00 6.44
      vertex -8.00 -42.00 22.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 -52.00 22.00
      vertex -14.44 -52.00 6.44
      vertex -8.00 -52.00 22.00
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 -42.00 22.00
      vertex -8.00 -42.00 22.00
      vertex -14.44 -42.00 6.44
    endloop
  endfacet
  facet normal 0.9239 -0.0000 0.3827
    outer loop
      vertex -8.00 42.00 22.00
      vertex -14.44 52.00 37.56
      vertex -14.44 42.00 37.56
    endloop
  endfacet
  facet normal 0.9239 -0.0000 0.3827
    outer loop
      vertex -8.00 42.00 22.00
      vertex -8.00 52.00 22.00
      vertex -14.44 52.00 37.56
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 42.00 22.00
      vertex -8.00 42.00 22.00
      vertex -14.44 42.00 37.56
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 52.00 22.00
      vertex -14.44 52.00 37.56
      vertex -8.00 52.00 22.00
    endloop
  endfacet
  facet normal 0.3827 -0.0000 0.9239
    outer loop
      vertex -14.44 42.00 37.56
      vertex -30.00 52.00 44.00
      vertex -30.00 42.00 44.00
    endloop
  endfacet
  facet normal 0.3827 -0.0000 0.9239
    outer loop
      vertex -14.44 42.00 37.56
      vertex -14.44 52.00 37.56
      vertex -30.00 52.00 44.00
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 42.00 22.00
      vertex -14.44 42.00 37.56
      vertex -30.00 42.00 44.00
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 52.00 22.00
      vertex -30.00 52.00 44.00
      vertex -14.44 52.00 37.56
    endloop
  endfacet
  facet normal -0.3827 -0.0000 0.9239
    outer loop
      vertex -30.00 42.00 44.00
      vertex -45.56 52.00 37.56
      vertex -45.56 42.00 37.56
    endloop
  endfacet
  facet normal -0.3827 -0.0000 0.9239
    outer loop
      vertex -30.00 42.00 44.00
      vertex -30.00 52.00 44.00
      vertex -45.56 52.00 37.56
    endloop
  endfacet
  facet normal -0.0000 -1.0000 0.0000
    outer loop
      vertex -30.00 42.00 22.00
      vertex -30.00 42.00 44.00
      vertex -45.56 42.00 37.56
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 52.00 22.00
      vertex -45.56 52.00 37.56
      vertex -30.00 52.00 44.00
    endloop
  endfacet
  facet normal -0.9239 -0.0000 0.3827
    outer loop
      vertex -45.56 42.00 37.56
      vertex -52.00 52.00 22.00
      vertex -52.00 42.00 22.00
    endloop
  endfacet
  facet normal -0.9239 -0.0000 0.3827
    outer loop
      vertex -45.56 42.00 37.56
      vertex -45.56 52.00 37.56
      vertex -52.00 52.00 22.00
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 42.00 22.00
      vertex -45.56 42.00 37.56
      vertex -52.00 42.00 22.00
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 52.00 22.00
      vertex -52.00 52.00 22.00
      vertex -45.56 52.00 37.56
    endloop
  endfacet
  facet normal -0.9239 -0.0000 -0.3827
    outer loop
      vertex -52.00 42.00 22.00
      vertex -45.56 52.00 6.44
      vertex -45.56 42.00 6.44
    endloop
  endfacet
  facet normal -0.9239 0.0000 -0.3827
    outer loop
      vertex -52.00 42.00 22.00
      vertex -52.00 52.00 22.00
      vertex -45.56 52.00 6.44
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 42.00 22.00
      vertex -52.00 42.00 22.00
      vertex -45.56 42.00 6.44
    endloop
  endfacet
  facet normal 0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 52.00 22.00
      vertex -45.56 52.00 6.44
      vertex -52.00 52.00 22.00
    endloop
  endfacet
  facet normal -0.3827 -0.0000 -0.9239
    outer loop
      vertex -45.56 42.00 6.44
      vertex -30.00 52.00 0.00
      vertex -30.00 42.00 0.00
    endloop
  endfacet
  facet normal -0.3827 0.0000 -0.9239
    outer loop
      vertex -45.56 42.00 6.44
      vertex -45.56 52.00 6.44
      vertex -30.00 52.00 0.00
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 42.00 22.00
      vertex -45.56 42.00 6.44
      vertex -30.00 42.00 0.00
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 52.00 22.00
      vertex -30.00 52.00 0.00
      vertex -45.56 52.00 6.44
    endloop
  endfacet
  facet normal 0.3827 -0.0000 -0.9239
    outer loop
      vertex -30.00 42.00 0.00
      vertex -14.44 52.00 6.44
      vertex -14.44 42.00 6.44
    endloop
  endfacet
  facet normal 0.3827 -0.0000 -0.9239
    outer loop
      vertex -30.00 42.00 0.00
      vertex -30.00 52.00 0.00
      vertex -14.44 52.00 6.44
    endloop
  endfacet
  facet normal -0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 42.00 22.00
      vertex -30.00 42.00 0.00
      vertex -14.44 42.00 6.44
    endloop
  endfacet
  facet normal -0.0000 1.0000 0.0000
    outer loop
      vertex -30.00 52.00 22.00
      vertex -14.44 52.00 6.44
      vertex -30.00 52.00 0.00
    endloop
  endfacet
  facet normal 0.9239 -0.0000 -0.3827
    outer loop
      vertex -14.44 42.00 6.44
      vertex -8.00 52.00 22.00
      vertex -8.00 42.00 22.00
    endloop
  endfacet
  facet normal 0.9239 -0.0000 -0.3827
    outer loop
      vertex -14.44 42.00 6.44
      vertex -14.44 52.00 6.44
      vertex -8.00 52.00 22.00
    endloop
  endfacet
  facet normal 0.0000 -1.0000 -0.0000
    outer loop
      vertex -30.00 42.00 22.00
      vertex -14.44 42.00 6.44
      vertex -8.00 42.00 22.00
    endloop
  endfacet
  facet normal -0.0000 1.0000 -0.0000
    outer loop
      vertex -30.00 52.00 22.00
      vertex -8.00 52.00 22.00
      vertex -14.44 52.00 6.44
    endloop
  endfacet
endsolid rig
```

</details>

---

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### BUPI
AI companion and robot orchestrator that runs locally. It remembers emotional state across sessions and lets it change system behavior.

- **Proof:** voice to hardware in ~350–700 ms on a real rig
- **Safety:** the validator has blocked a real motor command on a gas-sensor spike

`Python` `Electron` `Ollama` `CrewAI` `MQTT` `ESP32`

</td>
<td width="50%" valign="top">

### NagarSevak
Complaint platform for NMMC that ranks civic issues by urgency, with citizen, admin and field-worker portals. [Open citizen portal →](https://citizenz.vercel.app)

- **Proof:** 145-signal safety-weighted priority engine
- **Paper:** co-authored; presented at SCOE Avishkar 2025

`NLP` `React` `Vercel`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ReturnFlow AI
Voice-first agent for e-commerce returns and refunds in Hindi, Hinglish and Marathi.

- **Context:** Paytm Build for India hackathon prototype
- **Covers:** COD-aware policy engine, UPI refunds, audit ledger

`Next.js` `Groq` `Sarvam AI` `Supabase`

</td>
<td width="50%" valign="top">

### SPECTRA
Infrared-to-RGB colorization of Landsat 9 imagery for ISRO BAH 2026 (PS-10).

- **Design:** six-stage pipeline with a YOLOv8 validation step
- **Output:** formal technical proposal and pipeline architecture

`CLAHE` `ESRGAN` `SegFormer` `Pix2Pix` `YOLOv8`

</td>
</tr>
</table>

**Also built:** [UIVault](https://uivault1121.vercel.app) (41+ UI styles, one-click CSS) · BugHunt (AI coding mentor) · EcoTrack (OCR + GPS carbon tracker) · DisasterMap · PLUTO

---

## How BUPI works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#8250df','primaryTextColor':'#ffffff','primaryBorderColor':'#6639ba','lineColor':'#8b949e','tertiaryColor':'#ffffff'}}}%%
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

<details>
<summary><b>NagarSevak and SPECTRA pipelines</b></summary>
<br/>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#8250df','primaryTextColor':'#ffffff','primaryBorderColor':'#6639ba','lineColor':'#8b949e','tertiaryColor':'#ffffff'}}}%%
flowchart LR
    A["📱 Citizen complaint"] --> B["NLP engine<br/>145 signals"]
    B --> C["Priority score"]
    C --> D["🖥️ Admin dashboard"]
    D --> E["👷 Field worker portal"]
```

`Priority Score = (15 + NLP Signals) × Multipliers`

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#8250df','primaryTextColor':'#ffffff','primaryBorderColor':'#6639ba','lineColor':'#8b949e','tertiaryColor':'#ffffff'}}}%%
flowchart LR
    A["🛰️ Landsat 9 IR"] --> B["CLAHE"]
    B --> C["ESRGAN"]
    C --> D["SegFormer"]
    D --> E["Pix2Pix GAN"]
    E --> F["Color correction"]
    F --> G["YOLOv8 validation"]
```

</details>

---

## How I build

<table>
<tr>
<td width="50%" valign="top">

### Principles
- **Safety is a feature.** Every motor command passes a validator before it reaches hardware.
- **Local-first.** Models, memory and routing run on my own GPU, with cloud only as fallback.
- **Prove it on hardware.** Latency and safety blocks are measured on a real rig, not mocked.

</td>
<td width="50%" valign="top">

### Ask me about
- Why my robot refuses some commands
- Routing LLM calls on a 6 GB GPU
- Ranking civic complaints with 145 signals
- Auditing dark patterns in Indian apps

</td>
</tr>
</table>

---

## Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,js,ts,react,nextjs,nodejs,fastapi,postgres,supabase,arduino&perline=10&theme=dark">
  <img alt="Python, JavaScript, TypeScript, React, Next.js, Node.js, FastAPI, PostgreSQL, Supabase, Arduino" src="https://skillicons.dev/icons?i=py,js,ts,react,nextjs,nodejs,fastapi,postgres,supabase,arduino&perline=10&theme=light">
</picture>

**Also:** SQL · Ollama · CrewAI · Groq · OpenCV · ChromaDB · Whisper · ESP32 · MQTT

---

## Research and recognition

- **Published:** *Beyond the Guidelines*, a compliance audit of dark patterns in six major Indian social media platforms against CCPA 2023
- **Co-authored:** 145-rule safety-weighted NLP priority framework (NagarSevak)
- **Top 25:** HACKVERSE 2026 (Team TST)
- **Top 100:** HACKHAZARDS '26
- **Presented:** SCOE Avishkar 2025
- **Hackathon builds:** ReturnFlow AI (Paytm Build for India), BugHunt (Hindsight by Vectorize), DisasterMap (Build for Chaos), EcoTrack
- **Led:** Digital Communications as Director, Rotaract Club of Saraswati College (May 2025 – May 2026)

---

```text
  [•‿•]   thanks for stopping by.
 /|___|\  let's build something that moves.
  d   b
```

<div align="center">

<sub>Reach me on <a href="https://linkedin.com/in/sachinyadav1121">LinkedIn</a> · <a href="https://sachin-0.vercel.app">Portfolio</a> · Updated December 2026</sub>

</div>
