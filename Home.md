# 🤖Adam: a Robot therapist for autistic children

Welcome to the Wiki for **Adam: a Robot therapist for autistic children**! 
This documentation provides an organized guide for understanding, setting up, and contributing to the project.

---

## 🌟 Overview

Whether you're a developer, user, or contributor, this Wiki will help you get started quickly and dive deeper into the project.

<img src="https://github.com/cybernetic-m/LLM-autism-therapist/raw/main/gif/architecture.png" alt="High-Level Architecture" width="700" height="400">

The high-level architecture consists of the following main modules:

- **🎯 Social Signal Perception**  
  - Understands user social signals such as **emotion** and **gaze**.  
  - Converts **speech to text** for the LLMs using **Whisper API**.  

- **🗣️ Social Signal Generation**  
  - Produces **speech audio** from text via **Google TTS (gTTS)**.  
  - Executes **robot gestures** on-screen via **NAOqi / Choregraphe**.  

- **🧠 Social Reasoning**  
  - Fuses perceived signals and conversation context to decide **robot actions and gestures**.  
  - Core decision-making engine for interactions.  

- **💭 Mental Model**  
  - Maintains an **engagement score** based on gaze and emotion to adapt behavior.  
  - Guides **socially appropriate responses** during conversation.  

- **🗃️ Memory**  
  - Stores **long-term interaction history** in a **Neo4j graph database**.  
  - Tracks past sessions, preferences, and user-specific information.  

- **📚 Knowledge**  
  - Provides **system and user prompts** to LLMs to enforce social norms and rules.  
  - Guides how the robot should respond in different scenarios.  

#### 🙋 Social Reasoning LLMs
- **Therapist LLM** – Manages the conversation with the child, remembers past sessions, and implements Adam’s personality.  
- **Gesture LLM** – Chooses gestures based on context, robot response, and last gesture used.  
- **Database LLM** – Summarizes sessions and updates the Neo4j graph database for long-term memory.  

<img src="https://github.com/cybernetic-m/LLM-autism-therapist/raw/main/gif/low-level-arch.png" alt="low-Level Architecture" width="600" height="400">

The low-level architecture details **how modules interact and exchange data**:

- **Server**  
  - Central program managing **user interaction, LLMs, and engagement calculation**.  
  - Serves HTML pages for login and chat.  

- **Client (Browser)**  
  - Handles user login, records audio, and sends it to the server.  
  - Plays robot responses (text-to-speech) and displays gestures.  

- **Engagement Score Thread**  
  - Runs in parallel to calculate **real-time engagement metrics** using gaze and emotion.  

- **LLM Workflow**  
  - **Therapist LLM** generates robot text.  
  - **Gesture LLM** selects appropriate gesture.  
  - Server sends **gesture, sentence, and duration** to Choregraphe for visualization.  

---

## 🚀 Quick Links

| Section             | Description                                              |
|---------------------|----------------------------------------------------------|
| [Installation Guide](https://github.com/cybernetic-m/LLM-autism-therapist/wiki/Installation) | Detailed instructions to install and configure the project. |
| [Usage Guide](usage.md) | Detailed instructions to run the virtual robotic platform. |
| [Troubleshooting](troubleshooting.md) | Common issues and their resolutions.                   |
| [FAQs](faqs.md)     | Frequently asked questions about the project.            |

---

## 🛠️ Initial Setup

All the project can run on 🐧 Linux Ubuntu, we suggest you to install the 24.04 LTS version. 
You need also to install 🐳 Docker environment, because many softwares such as NAOqi and Choregraphe run on it.

### 📕 Prerequisites

Make sure you have the following installed:
- **🐧[Ubuntu OS](https://ubuntu.com/download/desktop)** (version 24.04 suggested)
- **🐳Docker**

If you do not have them, then follow the instructions in [Installation Guide](installation.md).

---

## 📂 Detailed Documentation

Explore the additional pages for more information:

- [Installation Guide](https://github.com/cybernetic-m/LLM-autism-therapist/wiki/Installation)
- [Usage Guide](usage.md)
- [Contribution Guide](contribution.md)
- [Troubleshooting](troubleshooting.md)
- [FAQs](faqs.md)

---

## 💬 Support

If you have questions or need help, feel free to:
- Open an [issue](https://github.com/cybernetic-m/LLM-autism-therapist/issues) on GitHub.
- Contact us directly at [romano.2043836@studenti.uniroma1.it](mailto:romano.2043836@studenti.uniroma1.it).

---

Happy fun! 🚀


