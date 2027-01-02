<img src="assets/header.svg" alt="Alioune Badara Diouf — Perception, Robotics, Computer Vision and Agentic AI" width="100%">

<p align="center">
  <a href="https://www.linkedin.com/in/alioune-badara-diouf-019036120"><img src="https://img.shields.io/badge/LinkedIn-Alioune%20Badara%20Diouf-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:badaradiouf101@gmail.com"><img src="https://img.shields.io/badge/Email-badaradiouf101-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://aliounediouf.github.io/"><img src="https://img.shields.io/badge/Portfolio-aliounediouf.github.io-0F4C81?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
</p>

I build **perception that has to work outside the lab**: robots that map a place they have never
seen and decide alone where to go next, sensor fusion that survives a failure, and deep-learning
models trained, quantised and deployed on constrained hardware inside instruments that ship to real
users. I also build the **LLM agents that drive them**, with planning, tool calls, guardrails and
human review, one of which is in daily service in a biology lab.

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>5</h3>peer-reviewed publications</td>
    <td align="center" width="25%"><h3>🏆</h3>Best Student Paper<br>IEEE MARSS 2023</td>
    <td align="center" width="25%"><h3>6 cm</h3>median position error<br>of a robot mapping a building</td>
    <td align="center" width="25%"><h3>1</h3>instrument designed end to end<br>and brought to market</td>
  </tr>
</table>

---

## 🚗 Robotics and perception

<table>
  <tr>
    <td width="58%">
      <a href="https://github.com/AliouneDiouf/home-robot-agent"><img src="assets/homerobot.gif" alt="A robot names the objects of a house and places them on its map" width="100%"></a>
    </td>
    <td width="42%" valign="top">
      <h4><a href="https://github.com/AliouneDiouf/home-robot-agent">Home Robot: learns a house, then you can ask it to go somewhere</a></h4>
      The robot explores a home it has never seen, names what it finds without a fixed class list,
      rebuilds each object from a depth camera and places it on its own map. It goes back to check
      whatever it is unsure about.<br><br>
      🏷️ <b>31 and 32 of 39 objects</b> correctly named, over two full visits<br>
      📍 Placed to within <b>5 to 6 cm</b>, median position error <b>2 cm</b><br>
      🙋 Ask it to go to the sofa and it asks which one<br>
      📉 The wrong names are counted and reported too, 6 to 11 of them<br><br>
      <code>YOLOE</code> <code>ONNX Runtime</code> <code>depth camera</code> <code>SLAM</code> <code>Nav2</code> <code>LangGraph</code>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AliouneDiouf/robot-explorer"><img src="assets/explorer.webp" alt="A robot explores a building alone while its map appears" width="100%"></a>
      <h4><a href="https://github.com/AliouneDiouf/robot-explorer">Robot Explorer: maps an unknown building, then comes back</a></h4>
      In simulation, the robot draws its map with a lidar, chooses alone where to go next, and
      returns to its starting point. In its last three full runs, in two buildings: <b>98 to
      99.9 %</b> of the space seen, and back to the start every time.<br>
      <code>ROS 2</code> <code>SLAM</code> <code>Nav2</code> <code>frontier exploration</code> <code>Gazebo</code> <code>Docker</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AliouneDiouf/camera-lidar-fusion"><img src="assets/fusion.gif" alt="A cyclist followed by a camera and a lidar, while the lidar is switched off" width="100%"></a>
      <h4><a href="https://github.com/AliouneDiouf/camera-lidar-fusion">Camera and lidar fusion: keeps tracking when a sensor fails</a></h4>
      One extended Kalman filter per object, corrected in turn by a camera and a lidar, on real
      KITTI recordings. On the drive kept for the final test: <b>0.58 m</b> median error, against
      1.40 m with the camera alone.<br>
      <code>EKF</code> <code>lidar</code> <code>YOLO11</code> <code>KITTI</code> <code>GPS / IMU</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AliouneDiouf/multi-person-tracking"><img src="assets/tracking.gif" alt="People tracked in a street at night by a moving camera" width="100%"></a>
      <h4><a href="https://github.com/AliouneDiouf/multi-person-tracking">Multi-person tracking: people keep their number when hidden</a></h4>
      Tracker written from scratch, with camera motion correction. On the MOT17 training videos:
      <b>296</b> identity switches, against 635 for ByteTrack with its default settings, from the
      same detections.<br>
      <code>Kalman</code> <code>Hungarian algorithm</code> <code>optical flow</code> <code>YOLO11</code> <code>MOT17</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AliouneDiouf/drone-search-agent"><img src="assets/drone.gif" alt="Drone Search Agent following a person" width="100%"></a>
      <h4><a href="https://github.com/AliouneDiouf/drone-search-agent">Drone Search Agent — spot a person from the air, then follow them</a></h4>
      A LangGraph agent turns a sentence into a mission: sweep a 40 m area, detect people,
      project each detection onto the ground, follow the right one. Every limit — area,
      duration, number of checks — is enforced by the code, not by the model.<br>
      <code>LangGraph</code> <code>YOLO11</code> <code>Kalman</code> <code>PX4 / ROS 2</code> <code>Docker</code>
    </td>
  </tr>
</table>
<p align="right"><sub>Footage: <a href="https://www.cvlibs.net/datasets/kitti/">KITTI</a> and <a href="https://motchallenge.net/data/MOT17/">MOT17</a>, CC BY-NC-SA 3.0</sub></p>


---

## 🔬 Vision systems in production

### EggSight, my vision model driven by an agent

<table>
  <tr>
    <td width="58%">
      <a href="https://github.com/AliouneDiouf/eggsight"><img src="https://raw.githubusercontent.com/AliouneDiouf/eggsight/main/docs/media/demo.gif" alt="EggSight analysing a batch of zebrafish eggs" width="100%"></a>
    </td>
    <td width="42%">
      My YOLO11 model connected to a <b>LangGraph</b> agent that counts live and dead
      zebrafish eggs, batch by batch.<br><br>
      ⚡ A batch analysed in <b>under 15 s</b> instead of 20–30 min by hand<br>
      🙋 Pauses for <b>human review</b> of the doubtful images only<br>
      📈 History and comparisons between batches in <b>under 10 s</b><br>
      🧪 <b>Used every day by the IBPS zebrafish facility, Sorbonne University</b><br><br>
      <code>LangGraph</code> <code>YOLO11</code> <code>Streamlit</code> <code>SQLite</code><br>
      <b><a href="https://github.com/AliouneDiouf/eggsight">→ See the project</a></b>
    </td>
  </tr>
</table>

### AQUANT, an instrument I took to market

<table>
  <tr>
    <td width="58%">
      <a href="https://github.com/AliouneDiouf/aquant-rotifer-counter"><img src="https://raw.githubusercontent.com/AliouneDiouf/aquant-rotifer-counter/main/media/demo_aquant.gif" alt="AQUANT counting rotifers" width="100%"></a>
    </td>
    <td width="42%">
      A benchtop instrument that replaces manual microscope counting of rotifers, the live
      feed of zebrafish larvae.<br><br>
      📷 Motorised scan with autofocus<br>
      🧠 RF-DETR / YOLOX, <b>int8</b>, ONNX Runtime on <b>Raspberry Pi 5</b><br>
      🎯 Egg-bearing vs non-egg-bearing, <b>97.6 % mAP</b><br>
      📊 Concentration, tank total and history in an offline touch app<br><br>
      Commercialised by <a href="https://www.planktovie.biz/shop/aquant">Planktovie</a>.<br>
      <b><a href="https://github.com/AliouneDiouf/aquant-rotifer-counter">→ See the project</a></b>
    </td>
  </tr>
</table>

### Other systems I designed and shipped

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AliouneDiouf/AutomatedInjectionOfZebrafishEmbryos"><img src="assets/injection.gif" alt="Robotic microinjection" width="100%"></a>
      <h4><a href="https://github.com/AliouneDiouf/AutomatedInjectionOfZebrafishEmbryos">Robotic microinjection of zebrafish embryos</a></h4>
      Vision-guided robot that picks the viable embryos, aligns the micropipette, detects
      contact from the image and injects — one embryo after another.<br>
      <code>YOLO segmentation</code> <code>tracking</code> <code>PyQt5</code> <code>Basler</code> <code>Arduino</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AliouneDiouf/On_Chip_Sorting_Zebrafish_Embryos"><img src="assets/sorting.gif" alt="On-chip sorting" width="100%"></a>
      <h4><a href="https://github.com/AliouneDiouf/On_Chip_Sorting_Zebrafish_Embryos">On-chip sorting of zebrafish embryos</a></h4>
      Embryos flow through a microfluidic chip; a detector reads their stage in real time and
      drives the pumps that route each one to its outlet.<br>
      <code>YOLOv8</code> <code>OpenCV</code> <code>microfluidics</code> <code>Arduino</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AliouneDiouf/Zebrametrique"><img src="assets/zebrametrics.gif" alt="Zebrametrics measuring a zebrafish" width="100%"></a>
      <h4><a href="https://github.com/AliouneDiouf/Zebrametrique">Zebrametrics — weigh and measure a fish in one key press</a></h4>
      One key press records the weight and the image together; the software finds the body and
      the fins, measures lengths and areas, and saves everything against the fish's ID.<br>
      <code>RF-DETR</code> <code>SAM 2</code> <code>HX711</code> <code>PyQt5</code> <code>Arduino</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AliouneDiouf/MyoCoach"><img src="assets/myocoach.gif" alt="MyoCoach" width="100%"></a>
      <h4><a href="https://github.com/AliouneDiouf/MyoCoach">MyoCoach — EMG training for amputees</a></h4>
      Open-source device that helps upper-limb amputees train their muscles before a
      myoelectric prosthesis, with games driven by muscle activity.<br>
      <code>EMG</code> <code>Arduino</code> <code>Raspberry Pi</code> <code>Flask</code>
    </td>
  </tr>
</table>


---

## 🤖 Agentic AI

Building LLM agents end to end: tool use, retrieval, guardrails, evaluation and deployment.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AliouneDiouf/ask-the-docs"><img src="assets/askthedocs.gif" alt="AskTheDocs" width="100%"></a>
      <h4><a href="https://github.com/AliouneDiouf/ask-the-docs">AskTheDocs — chat with any documentation</a></h4>
      An agent that indexes a documentation site from its <code>llms.txt</code> and answers with
      cited sources. Tested live on the LangChain and Stripe docs.<br>
      <code>LangChain</code> <code>RAG</code> <code>Pinecone</code> <code>OpenAI</code> <code>Streamlit</code>
    </td>
    <td width="50%" valign="top">
      <h4>What I look for in an agent</h4>
      An agent is only useful when its limits live in the code rather than in the prompt, when it
      asks instead of guessing, and when its answers can be scored. Every project below is built
      that way, and each one states the number it was measured on.<br><br>
      <code>LangGraph</code> <code>OpenAI Agents SDK</code> <code>CrewAI</code> <code>MCP</code> <code>RAG</code> <code>LLM as a judge</code>
    </td>
  </tr>
</table>

| Project | Highlight |
|---|---|
| [EggSight](https://github.com/AliouneDiouf/eggsight) | LangGraph workflow with `interrupt()` for operator review, checkpointer, SQLite history, history tools |
| [Home Robot Agent](https://github.com/AliouneDiouf/home-robot-agent) | Turns a goal in plain words into navigation on a semantic map, and asks which object you mean instead of guessing |
| [Drone Search Agent](https://github.com/AliouneDiouf/drone-search-agent) | Seven-node LangGraph with loops, Pydantic structured outputs, hard limits enforced in code, operator asked when a photo is unclear |
| [AskTheDocs](https://github.com/AliouneDiouf/ask-the-docs) | Agent + retrieval tool, one namespace per site, prompt-injection guard |
| [Civic Exam Assistant](https://github.com/AliouneDiouf/agentic-ai-learning/tree/main/projects/civic-exam-assistant) | **85.6 %** accuracy on 167 held-out exam questions, LLM-as-a-judge evaluation |
| [AI Act RAG](https://github.com/AliouneDiouf/agentic-ai-learning/tree/main/projects/ai-act-rag) | Questions on the EU AI Act answered with the page numbers they come from |
| [Digital Twin](https://github.com/AliouneDiouf/digital-twin) | Agent that answers recruiters in my name, with tool calling and notifications |
| [agentic-ai-learning](https://github.com/AliouneDiouf/agentic-ai-learning) | Courses, labs and progress: OpenAI Agents SDK, LangGraph, CrewAI, MCP |

Also here: [ZebAppDetect](https://github.com/AliouneDiouf/zebappdetect), an earlier web app that
reads the development stage of an embryo from a photo, and
[my portfolio site](https://github.com/AliouneDiouf/aliounediouf.github.io), where every project
is shown in video.

## 🛠️ Tech

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime">
  <img src="https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow Lite">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C/C++">
</p>
<p>
  <img src="https://img.shields.io/badge/RF--DETR-1F2937?style=flat-square" alt="RF-DETR">
  <img src="https://img.shields.io/badge/YOLOX%20%C2%B7%20YOLOv8%2Fv11-111F68?style=flat-square" alt="YOLO">
  <img src="https://img.shields.io/badge/YOLOE%20open--vocabulary-111F68?style=flat-square" alt="YOLOE open-vocabulary">
  <img src="https://img.shields.io/badge/SAM%202-111F68?style=flat-square" alt="SAM 2">
  <img src="https://img.shields.io/badge/int8%20quantisation-0F766E?style=flat-square" alt="int8 quantisation">
  <img src="https://img.shields.io/badge/Roboflow-6706CE?style=flat-square&logo=roboflow&logoColor=white" alt="Roboflow">
</p>
<p>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph">
  <img src="https://img.shields.io/badge/CrewAI-FF5A50?style=flat-square" alt="CrewAI">
  <img src="https://img.shields.io/badge/MCP-000000?style=flat-square" alt="MCP">
  <img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square" alt="Pinecone">
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
</p>
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2">
  <img src="https://img.shields.io/badge/SLAM%20%2B%20Nav2-22314E?style=flat-square" alt="SLAM and Nav2">
  <img src="https://img.shields.io/badge/Kalman%20%2F%20EKF-1F4FFF?style=flat-square" alt="Kalman filter and EKF">
  <img src="https://img.shields.io/badge/Camera%20%2B%20lidar%20fusion-1F4FFF?style=flat-square" alt="Camera and lidar fusion">
  <img src="https://img.shields.io/badge/PX4-03C7FC?style=flat-square" alt="PX4">
  <img src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square" alt="Gazebo">
</p>
<p>
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32">
  <img src="https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt5">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
</p>

## 📄 Research

<table>
  <tr>
    <td width="36%" align="center" valign="top">
      <img src="assets/marss2023_award.jpg" alt="Best Student Paper Award, IEEE MARSS 2023" width="100%"><br>
      <sub><b>Best Student Paper Award</b><br>IEEE MARSS 2023, Abu Dhabi</sub>
    </td>
    <td width="64%" valign="top">
      <b>PhD in Robotics</b> — <a href="https://iris.unibs.it/retrieve/152c712a-7b72-40e6-af7f-984e3eb792f4/Thesis_ABDIOUF%20%2814%29_compressed.pdf"><i>Robotic manipulation and characterization of biological micro-samples</i></a><br>
      Sorbonne University · Università di Brescia · CNR Milano<br><br>
      <b>Publications</b>
      <ul>
        <li><b>A. Diouf</b> et al., <a href="https://doi.org/10.1038/s41598-025-17946-7"><i>Combining deep learning and microfluidics for fast and noninvasive sorting of zebrafish embryo</i></a>, <b>Scientific Reports</b> 15, 37778, 2025.</li>
        <li><b>A. Diouf</b> et al., <a href="https://hal.sorbonne-universite.fr/hal-05380414"><i>Rotiferometer – an automated system for quantification of rotifer cultures</i></a>, <b>Aquacultural Engineering</b>, 102662, 2025.</li>
        <li><b>A. Diouf</b> et al., <a href="https://doi.org/10.1007/s12213-024-00167-y"><i>Robotic sorting of zebrafish embryos</i></a>, <b>Journal of Micro and Bio Robotics</b> 20, 2024.</li>
        <li><b>A. Diouf</b> et al., <a href="https://hal.sorbonne-universite.fr/hal-04228447"><i>Automatic sorting of zebrafish embryos using deep learning</i></a>, <b>IEEE MARSS 2023</b> — 🏆 Best Student Paper Award.</li>
        <li>A. Hammoud, <b>A. Diouf</b>, V. Perdereau, <a href="https://hal.science/hal-03545898"><i>A robotic in-hand manipulation dictionary based on human data</i></a>, <b>IEEE ICAR 2021</b>, pp. 961–967.</li>
      </ul>
    </td>
  </tr>
</table>

---

<p align="center">
  Let's talk about perception, vision on devices, lab automation or agents ·
  <a href="https://www.linkedin.com/in/alioune-badara-diouf-019036120">LinkedIn</a> ·
  <a href="mailto:badaradiouf101@gmail.com">badaradiouf101@gmail.com</a>
</p>
