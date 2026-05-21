# PathoTrace SafeWard

### AI-Powered MDR Infection Tracing & Intelligent Hospital Surveillance System
![Status](https://img.shields.io/badge/status-prototype-blue)
![License](https://img.shields.io/badge/license-academic-green)
![Stack](https://img.shields.io/badge/stack-Node.js%20%7C%20React%20%7C%20Kafka%20%7C%20Azure%20%7C%20PostgreSQL-orange)


## 📖 Overview

PathoTrace SafeWard is a scalable, cloud-native healthcare intelligence system designed to detect, trace, and contain Multidrug-Resistant (MDR) infections in hospitals.

It combines real-time data streaming, graph-based contact tracing, and AI-powered multilingual voice interaction to enable faster outbreak response, improved patient communication, and enhanced infection control workflows.

## 🚨 Problem Statement

Hospitals face critical challenges in managing MDR infections:

- ⏱ Manual contact tracing leads to delayed detection and response
- 📈 MDR infection rates are increasing rapidly
- 🕵️ Silent carriers remain undetected at admission
- 🔄 Lack of real-time systems causes uncontrolled spread

## 💡 Proposed Solution

PathoTrace SafeWard provides a real-time, automated MDR tracing ecosystem that:

- Digitizes and automates contact tracing
- Uses AI for early detection and outbreak analysis
- Enables voice-based patient interaction
- Eliminates language barriers with multilingual processing

## ⭐ Key Features
### 🔗 Dynamic Contact Tree Mapping

Generates live exposure graphs and tracks:
- Primary contacts (doctors, nurses)
- Secondary contacts (staff)
- Tertiary contacts (visitors)

### 🧬 Source Linkage Graph with Timeline

- Identifies infection origin
- Builds timestamped outbreak pathways
- Highlights weak infection control points

---

### 🎤 Voice-Driven Contact Screening Bot (Contact Tracing Integrated)

Automatically triggered when exposure is detected.

Calls:
- Primary contacts
- Secondary contacts
- Tertiary contacts

Collects:
- Symptoms (fever, cough, etc.)
- Interaction history
- Exposure confirmation

Features:
- Converts voice → text and stores data
- Provides alerts and medical guidance

👉 All responses are saved in the web system/database, helping doctors monitor patients and take faster decisions.

---

### 🌐 Multilingual AI Communication System

Accepts input in regional languages (Gujarati, Hindi, etc.)

Performs:
- Speech-to-text conversion
- Language detection
- Translation to English
- Responds back in the patient’s language

👉 Ensures inclusive healthcare communication.

---

### 🧠 AI-Based Early Recovery Analysis

- Predicts recovery trends
- Identifies high-risk patients
- Supports early medical decisions

---

## 🏗️ System Architecture

### 🔹 Tech Stack

| Layer | Technology |
|-------|-------------|
| Frontend | React.js |
| Backend | Node.js |
| Database | PostgreSQL (Neon) |
| Real-Time Stream | Apache Kafka |
| Voice Bot | Twilio + Azure Speech-to-Text |
| AI Services | Azure Cognitive Services |

---

## 🔄 Workflow

1. Patient speaks in any language
2. Speech converted to text
3. Language detected & translated to English
4. AI processes symptoms
5. Patient data is stored
6. Contact tracing graph updates
7. Source linkage graph updates
8. Voice bot calls exposed individuals
9. Responses stored in database
10. Doctors access data via web system

---

## ⚙️ Getting Started

### Prerequisites

- Node.js (v18+)
- PostgreSQL / Neon
- Apache Kafka
- Twilio Account
- Azure Speech & Cognitive Services

---

## 📥 Installation

```bash
git clone https://github.com/preeti-Chaurasia/mdr-fullstack-project
cd mdr_full_stackproject
npm install

.env
PORT=5000
DATABASE_URL=your_postgres_url
TWILIO_SID=your_sid
TWILIO_AUTH=your_auth_token
AZURE_SPEECH_KEY=your_key
AZURE_REGION=your_region

Run Project
npm start
```
## ✅ Feasibility

The system is feasible using existing AI, NLP, cloud, and real-time streaming technologies with scalable integration into hospital systems.

---

## ⚠️ Challenges

Major challenges include data privacy, multilingual speech handling, hospital system integration, and infrastructure management.

---

## 🌍 Impact

PathoTrace SafeWard enables faster outbreak detection, improves infection tracking, and supports early identification of silent carriers.

---

## 🎯 Benefits

The system helps reduce MDR spread, improves patient safety, saves medical staff time, and enhances hospital monitoring efficiency.



