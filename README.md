<!-- ═══════════════ HEADER ═══════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=230&section=header&text=Dhanush%20Dhamodharan&fontSize=50&fontColor=ffffff&fontAlignY=36&desc=AI%20%26%20Data%20Science%20Engineer%20%C2%B7%20Computer%20Vision%20%C2%B7%20Full-Stack%20Builder&descSize=17&descAlignY=58&animation=fadeIn" width="100%" alt="header"/>

<a href="https://github.com/Dhanush-Vel">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=22&duration=3200&pause=900&color=818CF8&center=true&vCenter=true&width=760&height=50&lines=Designing+human+experiences+in+code;Turning+raw+data+into+actionable+insights;Computer+Vision+%7C+Machine+Learning+%7C+Full-Stack;Building+intelligent+systems+that+ship" alt="Typing SVG"/>
</a>

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=Dhanush-Vel&label=Profile+Views&color=6366f1&style=for-the-badge)
![Followers](https://img.shields.io/github/followers/Dhanush-Vel?style=for-the-badge&logo=github&color=6366f1&labelColor=0d1117)
![Repos](https://img.shields.io/badge/Repositories-20-8b5cf6?style=for-the-badge&logo=git&logoColor=white&labelColor=0d1117)
![CGPA](https://img.shields.io/badge/CGPA-8.91-06b6d4?style=for-the-badge&logo=googlescholar&logoColor=white&labelColor=0d1117)
![Open to Work](https://img.shields.io/badge/Open%20to-Internships%20%26%20Collabs-22c55e?style=for-the-badge&labelColor=0d1117)

<br/>

[![Email](https://img.shields.io/badge/Email-dhanushsinger872@gmail.com-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dhanushsinger872@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dhanush%20Dhamodharan-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhanush-dhamodharan-arumugam-vel-24606132b/)
[![Instagram](https://img.shields.io/badge/Instagram-@thisisdhanu-e4405f?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/thisisdhanu)

</div>

---

## 👋 About Me

```text
┌─────────────────────────────────────────────────────────────────┐
│  NAME       →  Dhanush Dhamodharan                              │
│  DEGREE     →  B.Tech, Artificial Intelligence & Data Science   │
│  COLLEGE    →  Vel Tech High Tech Engineering College (2024–28) │
│  CGPA       →  8.91                                             │
│  LOCATION   →  Chennai, Tamil Nadu, India 🇮🇳                    │
│  ROLE       →  Class Representative & Placement Coordinator     │
│  INTERNSHIP →  Computer Vision Intern @ NSIC (Govt. of India)   │
│  CREATOR    →  Tech content · 2.5 Lakh+ reach on Instagram      │
│  STATUS     →  🟢 Open to internships, collaborations & roles    │
└─────────────────────────────────────────────────────────────────┘
```

I'm an AI & Data Science undergraduate who builds **intelligent, production-style software** — from satellite-based crop-yield models and CCTV facial-recognition pipelines to full-stack college and ERP platforms. I like the full loop: **data → model → API → polished UI → deployed product.**

Alongside engineering, I run **[@thisisdhanu](https://www.instagram.com/thisisdhanu)**, where I break down tech and AI for a growing audience of builders. That means I can *build it* and *explain it* — a rare combination in a team.

---

## ⭐ Featured Project

<div align="center">

### 🛰️ Velan AI — Next-Gen GPS-Verified College Management Platform

*An enterprise-grade College Management Platform with three role-based portals, GPS-verified geofenced attendance, and real-time everything.*

![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178c6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18.3-61dafb?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5.4-646cff?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-3.4-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.19-000000?style=for-the-badge&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5.22-2d3748?style=for-the-badge&logo=prisma&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.7-010101?style=for-the-badge&logo=socketdotio&logoColor=white)

</div>

| 🔥 Capability | ⚙️ How it works |
| :--- | :--- |
| **3 Role-Based Portals** | Separate **Admin**, **Faculty** and **Student** experiences with JWT-based RBAC |
| **GPS-Verified Geofenced Attendance** | Faculty anchors a location (<30 m accuracy), sets radius (50 / 100 / 250 / 500 m) and a countdown; students are verified **server-side** with the **Haversine formula** |
| **Anti-Spoofing Engine** | Detects mock location providers, teleport jumps (>45 m/s) and synthetic zero-accuracy readings |
| **Hardware Device Lock** | *One phone, one account* — persistent device ID with an admin **Approve & Rebind** workflow and audit logs |
| **Timetable Builder** | Mon–Sat weekly grid with **live conflict detection** (faculty double-booking, room clashes), multi-period lab blocks and a heuristic **auto-generate solver** |
| **Real-Time Layer** | Socket.IO pushes class-targeted alerts and a **live attendance board** with Leaflet / OpenStreetMap pins |
| **ExcelJS Engine** | Colour-coded monthly registers, frozen headers, auto-calculated totals, shortage lists (<75%) and GPS-vs-manual reports |
| **Class-Exclusive Chat + AI Assistant** | Real-time class chat and a collegiate AI assistant |
| **Laptop Demo Mode** | GPS simulator presets (in-classroom, canteen, outside-boundary) for instant evaluation |
| **Deployment** | **Vercel** (React) → **Render** (Express + Socket.IO) → **Supabase** (Postgres + Storage), with automated tests for geofence maths, anti-spoofing and auth |

```mermaid
flowchart LR
    A[📱 Student / Faculty / Admin<br/>React + Vite + Tailwind] -- REST + Socket.IO --> B[🖥️ Node.js · Express API<br/>Render]
    B --> C[(🗄️ Supabase Postgres<br/>via Prisma ORM)]
    B --> D[(📦 Supabase Storage<br/>PDFs · Images)]
    B -. Haversine + Anti-Spoof .-> E{{📍 Geofence Verifier}}
```

<div align="center">

[![View Velan AI](https://img.shields.io/badge/🚀_Explore_Velan_AI-Repository-6366f1?style=for-the-badge)](https://github.com/Dhanush-Vel?tab=repositories)

</div>

---

## 🚀 More Projects

<table>
<tr>
<td width="50%" valign="top">

### 🌱 SmartIrrigate
**AI-Powered IoT Smart Irrigation & Remote Monitoring System**
ESP32 + Raspberry Pi 4B edge stack with a FastAPI backend and React dashboard — predictive analytics and anomaly detection for remote farm monitoring.

`ESP32` `Raspberry Pi` `FastAPI` `React` `IoT`

[🔗 Live Demo](https://greenishai.vercel.app/login)

</td>
<td width="50%" valign="top">

### 🌾 AgroInsight AI
**Smart Agriculture Prediction Platform for India**
Predicts crop yield at district/taluk level by fusing satellite imagery, weather, soil indices and historical yield data with ML regressors.

`Python` `Satellite Data` `ML Regressors` `JavaScript`

[📂 Repo](https://github.com/Dhanush-Vel/Crop-Yield-Prediction-Using-Satellite-Data-) · [🔗 Live Demo](https://elite-agro-woad.vercel.app/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎥 AI-Based Real-Time Student Tracking (CCTV)
Turns existing CCTV infrastructure into automated facial-recognition attendance, student tracking and safety monitoring.

`Python` `OpenCV` `Deep Learning` `CNN`

[📂 Repo](https://github.com/Dhanush-Vel/AI-Based-Students-Tracking-System-Using-CCTV---Mini-Project-Vel-)

</td>
<td width="50%" valign="top">

### 🧾 Vel One ERP AI
**Intelligent Wholesale Billing & Inventory Platform**
Wholesale billing, real-time inventory, customer ledger tracking and automated WhatsApp invoicing.

`ERP` `Ledger Analytics` `Inventory` `WhatsApp API`

[🔗 Live Demo](https://avmplastics.vercel.app/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎓 EduSync AI
**Intelligent Student Attendance & Management System**
QR-based, AI-driven digital campus platform for attendance, secure student data and academic administration.

`Full-Stack` `QR Attendance` `Database Systems`

[🔗 Live Demo](https://elite-qr-attendence-system.vercel.app/)

</td>
<td width="50%" valign="top">

### 🍎 RIPENX *(in progress)*
**AI-Powered Non-Invasive Handheld Device**
Detects fruit ripeness, sweetness and artificial ripening — being built at the Vel Tech High Tech **AICTE IDEA Lab**.

`Hardware` `AI` `Sensing`

</td>
</tr>
</table>

<div align="center">

[![Portfolio](https://img.shields.io/badge/🌐_Full_Portfolio-My--Portfolio-8b5cf6?style=for-the-badge)](https://github.com/Dhanush-Vel/My-Portfolio)

</div>

---

## 🧠 Tech Arsenal

<div align="center">

**Languages & Core**

![Python](https://img.shields.io/badge/Python-3776ab?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ed8b00?style=for-the-badge&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-00599c?style=for-the-badge&logo=c&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/MySQL-4479a1?style=for-the-badge&logo=mysql&logoColor=white)

**AI / ML / Vision**

![OpenCV](https://img.shields.io/badge/OpenCV-5c3ee8?style=for-the-badge&logo=opencv&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-ff6f00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-f7931e?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

**Full-Stack & Cloud**

![React](https://img.shields.io/badge/React-20232a?style=for-the-badge&logo=react&logoColor=61dafb)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2d3748?style=for-the-badge&logo=prisma&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ecf8e?style=for-the-badge&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-f05032?style=for-the-badge&logo=git&logoColor=white)

**IoT & Hardware**

![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-a22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-e7352c?style=for-the-badge&logo=espressif&logoColor=white)

</div>

---

## 💼 Experience & Leadership

```text
2025 ──●── Computer Vision Intern · NSIC (National Small Industries Corp. Ltd, Govt. of India)
         └─ Image processing with Python & OpenCV · object detection & tracking foundations · CNNs for vision tasks

2024 ──●── Class Representative & Placement Coordinator · Vel Tech High Tech Engineering College
  →      └─ Stakeholder management, team coordination and placement-drive leadership

2024 ──●── Instagram Tech Content Creator · @thisisdhanu
  →      └─ 2.5 Lakh+ reach · simplifying AI & tech for a community of modern builders
```

---

## 🏅 Certifications

| Certification | Issuer | Year |
| :--- | :--- | :---: |
| Azure AI Fundamentals: Machine Learning | Infosys Springboard | 2026 |
| Oracle Cloud Infrastructure AI Foundations | Infosys Springboard | 2026 |
| Amazon SageMaker | Udemy | 2026 |
| Introduction to Machine Learning | Infosys Springboard | 2026 |
| Databases and SQL for Data Science | IBM (Coursera) | 2025 |
| Data Science & Analytics Foundations | HP LIFE | 2025 |
| Enhancing Soft Skills and Personality | NPTEL-Swayam | 2025 |

---

## 📊 GitHub Analytics

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=Dhanush-Vel&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=818cf8&icon_color=8b5cf6&include_all_commits=true&count_private=true" alt="Stats"/>
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Dhanush-Vel&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=818cf8" alt="Top Languages"/>

<img src="https://streak-stats.demolab.com?user=Dhanush-Vel&theme=tokyonight&hide_border=true&background=0d1117&ring=8b5cf6&fire=f97316&currStreakLabel=818cf8" alt="Streak"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Dhanush-Vel&theme=tokyo-night&hide_border=true&bg_color=0d1117&color=818cf8&line=8b5cf6&point=ffffff&area=true&area_color=6366f1" width="100%" alt="Activity Graph"/>

<img src="https://github-profile-trophy.vercel.app/?username=Dhanush-Vel&theme=tokyonight&no-frame=true&no-bg=true&margin-w=12&row=1&column=6" alt="Trophies"/>

</div>

---

## 🎯 What I'm Looking For

- 🧑‍💻 **Internships & entry roles** in AI/ML, Computer Vision, Data Science or Full-Stack
- 🤝 **Collaborations** on CCTV/vision systems, agri-AI models, campus & ERP platforms
- 🎤 **Creator partnerships** and tech-education content

> *"True innovators don't adapt to technology; they merge code, creativity, and leadership to shape the digital identity of tomorrow."*

---

<div align="center">

### 📬 Let's Build Something Great

[![Email Me](https://img.shields.io/badge/Hire_Me-dhanushsinger872@gmail.com-6366f1?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dhanushsinger872@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Connect-LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhanush-dhamodharan-arumugam-vel-24606132b/)
[![Instagram](https://img.shields.io/badge/Follow-@thisisdhanu-e4405f?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/thisisdhanu)

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=14&duration=4000&pause=1000&color=818CF8&center=true&vCenter=true&width=600&lines=Designed+to+inspire.+Built+for+the+future." alt="footer typing"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=110&section=footer" width="100%" alt="footer"/>

</div>
