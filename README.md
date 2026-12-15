<div align="center">

# Eya Manaa

**AI Enthusiast | Computer Vision, Generative AI & Agentic AI**

École Supérieure des Communications de Tunis (Sup'Com) | Université de Carthage

![Profile Views](https://komarev.com/ghpvc/?username=Eya-Manaa2&style=flat-square&color=blue)
![GitHub followers](https://img.shields.io/github/followers/Eya-Manaa2?style=flat-square&label=Followers&maxAge=2592000)

</div>

---

## Profile

Telecommunications Engineering student focused on applied AI, with hands-on work across **Computer Vision, Deep Learning, and LLM-powered applications**. Built and evaluated vision models, including a Tunisian Sign Language recognition system reaching **98.29% top-1 accuracy** with **~18.6 ms inference**, and developed RAG- and voice-based assistants for education and civic services.

**Seeking opportunities in**: AI/ML, Computer Vision, Generative AI, and Agentic AI.

---

## AI Interests

- **Agentic AI**: LLMs, Retrieval-Augmented Generation (RAG), autonomous agent systems
- **Generative AI**: NLP, embeddings, vector databases, prompt engineering
- **Computer Vision**: Hand detection, gesture recognition, image segmentation, real-time inference, Edge AI
- **Deep Learning**: YOLO architectures, neural network design, model optimization, data augmentation
- **Real-Time AI Systems**: Mobile deployment, TensorFlow Lite, performance optimization
- **Scientific Machine Learning**: Neural emulators of physics simulations, surrogate modeling, uncertainty quantification

---

## Featured Projects

### 🧠 P2M - Tunisian Sign Language Gesture Recognition
**Computer Vision, Deep Learning & Edge AI**

Research project for recognizing 26 words from Tunisian Sign Language with real-time mobile deployment.

**Key Results**:
- 98.29% Top-1 accuracy, 99.70% Top-5 accuracy
- ~18.6ms inference latency
- 3,338 images proprietary dataset across 26 classes
- YOLOv8m cascade architecture for detection and classification

**Technical Stack**: Python, YOLOv8, TensorFlow Lite, Flutter, OpenCV

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/P2M-Pose-to-Movement)

---

### 🌍 AtmoEmu - Neural Emulator for Infrared Radiative Transfer
**Scientific Machine Learning, Physics Simulation & PyTorch**

Neural emulator of a line-by-line infrared radiative transfer model: a NumPy physics code computes top-of-atmosphere radiance for layered atmospheres, and PyTorch networks learn to reproduce it orders of magnitude faster.

**Key Results**:
- Physics reference: 50-layer hydrostatic atmospheres, ~3,200 spectral lines with Voigt profiles, Beer-Lambert transmission, Planck emission, 200 IR channels (5.7–18 µm)
- 11,000 simulated atmospheres, with held-out test and out-of-distribution (warmer, more humid, CO₂-rich) sets
- 0.047 K brightness-temperature RMSE on unseen atmospheres (multi-output MLP), 0.14 K with a FiLM-conditioned MLP
- ×17,900 speedup over the reference (14 µs vs 258 ms per atmosphere on one CPU core)
- 45 training runs over 2–3 seeds: architecture ablations, data scaling, and a VAE with calibrated uncertainty
- 53 unit tests against physical laws (Stefan-Boltzmann, Kirchhoff, convergence order)

**Technical Stack**: Python, NumPy, PyTorch, Matplotlib, pytest

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/AtmoEmu)

---

### 🤖 Course-AI-Agent - Interactive Document Analysis
**Agentic AI, NLP & RAG**

Retrieval-Augmented Generation pipeline for technical document analysis and querying.

**Key Features**:
- Complete RAG pipeline with PDF extraction and segmentation
- HuggingFace embeddings and ChromaDB vector search
- Local LLM integration via Ollama (Mistral/phi3)
- Interactive Streamlit interface with multi-format export

**Technical Stack**: Python, LangChain, Ollama, ChromaDB, HuggingFace, Streamlit

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/Course-AI-Agent)

---

### 🧪 AI Test Case Harmonizer - Test Quality & Automation Readiness
**Applied NLP, Software Testing & Human-Centered Evaluation**

Platform for analyzing functional test repositories, identifying duplicate candidates, standardizing scenarios into reusable keywords, and assessing automation readiness.

**Key Features**:
- Import test cases from CSV, Excel, JSON, or text
- Semantic similarity analysis, candidate grouping, and duplicate detection
- Human-reviewed scenario standardization and keyword catalog
- Automation-readiness scoring, quality dashboard, and exportable results
- Blind dual-annotator protocol prepared for 1,891 test-case pairs

**Technical Stack**: Python, Streamlit, FastAPI, scikit-learn, pandas, pytest

**Evaluation Status**: Human annotations are pending; no domain-level precision, recall, or F1 results are claimed.

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/AI-TestCase-Harmonizer)

---

### 🌍 DALIL - Inclusive Social Services Guide
**Civic Tech, Accessibility & AI**

Digital guide helping Tunisian families discover relevant public services through a voice assistant, personalized guidance, an office map, and an offline USSD mode.

**Key Features**:
- Voice interaction with Tunisian Darija support
- Personalized service recommendations for families
- Interactive map of nearby offices
- Offline access through USSD-style navigation

**Technical Stack**: Next.js, TypeScript, React, Leaflet, Groq, AI SDK

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/DALIL)

---

### � Atrium Sillage - Agentic AI Detective Game
**Agentic AI, Game Development & Interactive Storytelling**

Interactive murder mystery game where AI agents actively play a role in the story through tool-calling and state management.

**Key Features**:
- NPC interrogation agent with tools (revealClue, setComposure, leaveRoom)
- Director agent for ambient storytelling and suspect movement
- State-aware agents that track discovered clues and stress levels
- Isometric room view inspired by Habbo Hotel
- Graceful degradation with fallback case system

**Technical Stack**: Next.js 15, React, Vercel AI SDK, Google Gemini, ToolLoopAgent, TypeScript

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/Atrium-Sillage)

---

### 🛡️ INSURANCE - AI-Powered Underwriting System
**Agentic AI, RAG & Enterprise Applications**

Insurance underwriting platform with AI agents for automated case processing, document analysis, and risk assessment.

**Key Features**:
- Multi-database support (PostgreSQL, MongoDB, SQLite)
- RAG-powered knowledge base for policy documents
- AI agents for automated underwriting decisions
- Document processing and compliance tracking
- Real-time dashboard with KPIs and metrics

**Technical Stack**: Next.js 15, TypeScript, RAG, Vector Databases, Docker, CI/CD

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/INSURANCE)

---

### �📚 Study-Nest - Cross-Platform Study Organizer
**EdTech, AI & Mobile Development**

Study workspace for organizing subjects, notes, files, favorites, and study tasks, with an AI assistant across web and mobile.

**Key Features**:
- Subject and document organization with favorites and notes
- AI-powered study assistance
- Flutter mobile app with Firebase authentication and cloud storage
- Web app built with Next.js and React

**Technical Stack**: Next.js, React, TypeScript, Flutter, Firebase, Groq

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/Study-Nest)

---

### 📡 Net-Platform - Real-Time Telecom Data Processing
**Data Engineering & Network Analytics**

Real-time platform for ingesting, processing, analyzing, and visualizing telecom network events.

**Key Features**:
- Kafka-based event streaming with a Java processing service
- Historical batch analytics and telecom KPIs with Spark/PySpark
- Elasticsearch storage and Kibana dashboards
- Docker-based local infrastructure and performance benchmarks

**Technical Stack**: Python, Java, Apache Kafka, Apache Spark, Elasticsearch, Kibana, Docker

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/Net-Platform)

---

### ☁️ IaaS Automation - VMware Infrastructure Platform
**Infrastructure as Code & DevOps**

Mini IaaS platform that provisions and configures VMware vSphere virtual machines from declarative YAML requests.

**Key Features**:
- VM provisioning and network configuration with Terraform
- Automated system and service configuration with Ansible
- End-to-end deployment validation and infrastructure documentation
- CI checks for infrastructure, playbooks, scripts, and configuration

**Technical Stack**: Terraform, Ansible, VMware vSphere, Bash, GitHub Actions

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/Automatisation-plateforme-laaS)

---

### 📊 V2V Channel Experimental Modeling
**Statistical Analysis & Channel Modeling**

Statistical study of multipath propagation in urban and highway V2V scenarios.

**Key Contributions**:
- Statistical analysis of Doppler, coherence time, and sampling frequency
- Rayleigh and Rice channel modeling and comparison
- Numerical optimization with Python and SciPy
- BPSK transmission simulation over AWGN, Rayleigh, and Rice channels

**Technical Stack**: Python, SciPy, NumPy, Statistical Analysis

---

## Engineering Experience

### 🤖 ROBOCTL PRO - Multi-Robot Simulation Platform
**Engineer Internship - Enova Robotics**

Web platform for simulation, supervision, and control of collaborative robots JAKA Zu5 and UR5.

**Key Contributions**:
- Distributed architecture with React, TypeScript, Node.js, Express, Socket.IO
- 3D visualization with Three.js / React Three Fiber
- Real-time command and telemetry exchanges
- TCP/IP integration with real robots and URSim environment

**Technical Stack**: React, TypeScript, Node.js, Express, Socket.IO, Three.js

---

### 🚗 CarShare - Cross-Platform Car Sharing
**Mobile Application**

Car-sharing mobile application with real-time tracking and secure payment integration.

**Technical Stack**: Flutter, Firebase, Google Maps API, Stripe

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/CarShare)

---

### 🎓 SCHOOLA-TAAWON - Educational Collaboration Platform
**Web Application**

School management system for teacher-student-parent communication and collaboration.

**Technical Stack**: React, Node.js, MongoDB, Socket.IO

[![View Project](https://img.shields.io/badge/View-Project-blue?style=flat-square)](https://github.com/Eya-Manaa2/SCHOOLA-TAAWON)

---

## Technical Skills

### Agentic AI & Generative AI
- **Agentic AI**: LLMs, autonomous agent systems, prompt engineering, agent orchestration
- **Generative AI**: NLP, Retrieval-Augmented Generation (RAG), embeddings, vector databases
- **Frameworks**: HuggingFace, Ollama, ChromaDB, LangChain

### Computer Vision & Deep Learning
- **Computer Vision**: YOLOv8, image processing, hand detection, region of interest extraction, classification, image segmentation, real-time inference, Edge AI
- **Deep Learning**: Neural network design, model optimization, data augmentation strategies, transfer learning, model evaluation
- **Machine Learning**: Model analysis and evaluation, detection and classification, statistical modeling

### Programming Languages
- Python (primary), C/C++, Java, JavaScript, TypeScript

### Web & Mobile Development
- React, Node.js, Express, Flutter, React Native, Streamlit

### Robotics & 3D
- JAKA Zu5, UR5, URSim, Three.js, React Three Fiber

### Networks & Systems
- TCP/IP, Socket.IO, Linux, Bash, Git, GitHub

### Scientific Methods
- Statistical modeling, experimentation, data analysis, model fitting, experimental validation

---

## GitHub Stats

<div align="center">

![Eya's GitHub stats](https://github-readme-stats.vercel.app/api?username=Eya-Manaa2&show_icons=true&theme=radical&hide_border=true&include_all_commits=true&count_private=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Eya-Manaa2&layout=compact&theme=radical&hide_border=true)

![GitHub Streak](https://github-streak-stats.herokuapp.com/?user=Eya-Manaa2&theme=radical&hide_border=true)

</div>

---

## Tech Stack

<div align="center">

### Computer Vision & Deep Learning
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-00FFFF?style=for-the-badge&logo=ultralytics&logoColor=black)

### Agentic AI & Generative AI
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![ChromaDB](https://img.shields.io/badge/ChromaDB-7C52FF?style=for-the-badge&logo=chromadb&logoColor=white)

### Web & Mobile
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

### Tools & Platforms
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

</div>

---

## Activity Graph

<div align="center">

[![Eya's activity graph](https://github-readme-activity-graph.vercel.app/graph?username=Eya-Manaa2&theme=react-dark)](https://github.com/Eya-Manaa2/github-readme-activity-graph)

</div>

---

## Education

### Diplôme d'Ingénieur en Télécommunications
**École Supérieure des Communications de Tunis (Sup'Com)** | 2024 – 2027
- Université de Carthage, Tunisia

### Cycle Préparatoire – Physique-Chimie
**École Supérieure des Sciences et Technologies de Hammam Sousse (ESSTHS)** | 2022 – 2024
- Tunisia

---

## Awards & Engagement

<div align="center">

![GitHub Trophy](https://github-profile-trophy.vercel.app/?username=Eya-Manaa2&theme=radical&no-frame=true&margin-w=8)

</div>

- 🏆 **3rd Place** – National Hackathon: SOS App
- 🏆 **7th Place** – Entrepreneurship Challenge: SpeakApp Mobile
- 👥 **Executive Board Member** – GDSC Sup'Com, 2025–2026
- 🎓 **ASEST** – Participation in educational and awareness activities

---

## Certifications

- **CCNA 1–3** (Cisco)
- **AWS Cloud Fundamentals**
- **AI Fundamentals & Agentic AI** (DataCamp)
- **Machine Learning & Deep Learning** (DataCamp)

---

## Languages

- **Arabic**: Native
- **French**: B2
- **English**: B2

---

## Contact Information

<div align="center">

[![Email Personal](https://img.shields.io/badge/Email-eyamanaa3@gmail.com-blue?style=flat-square&logo=gmail&logoColor=white)](mailto:eyamanaa3@gmail.com)
[![Email Sup'Com](https://img.shields.io/badge/Email-eya.manaa@supcom.tn-red?style=flat-square&logo=gmail&logoColor=white)](mailto:eya.manaa@supcom.tn)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/eya-manaa)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat-square&logo=github&logoColor=white)](https://github.com/Eya-Manaa2)
[![Research Portfolio](https://img.shields.io/badge/Portfolio-View-green?style=flat-square&logo=github&logoColor=white)](https://github.com/Eya-Manaa2/Eya-Manaa-Portfolio)

📍 Tunisia | 📱 +216 54 292 443

</div>

---

## Academic Collaboration

Open to research collaborations in:
- Computer Vision and Deep Learning applications
- Real-time AI systems and Edge AI deployment
- Generative AI and LLM applications
- Human-AI interaction systems
- Robotics and intelligent systems

---

<div align="center">

### ⭐ If you find my projects interesting, please consider giving them a star!

![GitHub stars](https://img.shields.io/github/stars/Eya-Manaa2?style=social)

**Made with ❤️ by Eya Manaa**

</div>

---

*Last Updated: December 2026*
