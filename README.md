# Alioune Badara Diouf

**R&D Engineer — Computer Vision, Embedded AI & Robotics**
PhD in Robotics · ISIR (UMR 7222), Sorbonne University — Paris, France

I build vision systems that have to work outside the lab: deep learning models trained,
quantised and deployed on constrained hardware, inside instruments that ship to real users.
I am now extending that work to **agentic AI** — LLM-driven systems that plan, call tools
and act on real data.

### What I work on

- **Detection & classification** on highly variable biological samples — YOLOX, RF-DETR, YOLOv8/v11
- **Embedded inference** — int8 post-training quantisation, ONNX Runtime, TFLite, Edge Impulse, ARM targets
- **From model to product** — acquisition, annotation, training, evaluation, deployment, commissioning

### Currently: agentic AI

Building LLM agents end to end — tool use, multi-agent orchestration, guardrails,
evaluation and deployment — with the **OpenAI Agents SDK**, **LangGraph**, **CrewAI**
and the **Model Context Protocol (MCP)**.

The goal is to bring agents to the systems I already know: lab instruments,
vision pipelines and the data they produce.
Progress, labs and notes: **[agentic-ai-learning](https://github.com/AliouneDiouf/agentic-ai-learning)**

### Featured: AQUANT — automated rotifer counter

<a href="https://github.com/AliouneDiouf/aquant-rotifer-counter">
  <img src="https://raw.githubusercontent.com/AliouneDiouf/aquant-rotifer-counter/main/media/demo_aquant.gif" alt="AQUANT counting rotifers" width="640">
</a>

Benchtop instrument I designed end to end that replaces manual microscope counting of rotifers,
the live feed of zebrafish larvae. A stepper motor turns the sample disc under a camera with motorised
autofocus; an **RF-DETR / YOLOX** detector quantised to **int8** runs on a **Raspberry Pi 5**
(ONNX Runtime) and tells egg-bearing from non-egg-bearing rotifers (**97.6 % mAP**).
The device gives the concentration per mL, the egg-bearing ratio and the tank total through an
offline touch-screen app (Flask, SQLite, Chart.js). Commercialised by [Planktovie](https://www.planktovie.biz/shop/aquant).
→ **[Project page, photos and demo](https://github.com/AliouneDiouf/aquant-rotifer-counter)** (code and models are proprietary)

### Selected work

- **[AQUANT](https://github.com/AliouneDiouf/aquant-rotifer-counter)** — automated rotifer counter (above).
- **[Automated microinjection of zebrafish embryos](https://github.com/AliouneDiouf/AutomatedInjectionOfZebrafishEmbryos)** —
  vision-guided robot that targets viable embryos, detects contact from the image and injects them.
- **[On-chip sorting of zebrafish embryos](https://github.com/AliouneDiouf/On_Chip_Sorting_Zebrafish_Embryos)** —
  YOLO detection driving microfluidic pumps in real time. Part of my PhD.
- **5 peer-reviewed publications**, including a Best Student Paper Award at IEEE MARSS 2023
  and an article in *Scientific Reports* (2025).

### Tech

`Python` `PyTorch` `ONNX Runtime` `TensorFlow Lite` `OpenCV` `C/C++`
`Flask` `PyQt5` `SQLite` `Chart.js` `Raspberry Pi` `ESP32` `Arduino` `Linux` `Git`

**Vision models** · `RF-DETR` `YOLOX` `YOLOv8/v11` · int8 quantisation · Roboflow

**Agentic AI** · `OpenAI API` `OpenAI Agents SDK` `LangGraph` `CrewAI` `MCP`

### Reach me

[badaradiouf101@gmail.com](mailto:badaradiouf101@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/alioune-badara-diouf-019036120)
