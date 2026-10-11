# 📜 TarikhAlHuroob (تاريخ الحروب) — Moroccan History AI & Knowledge Engine

<div align="center">

[![Next.js](https://img.shields.io/badge/Next.js-14%2B-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-LLM-8E75C2?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

<p align="center">
  <strong>An automated end-to-end Big Data & AI pipeline harvesting academic historical archives, extracting multi-source chronicles, and presenting an interactive multilingual timeline with verifiable paragraph-level citations.</strong>
</p>

</div>

---

## 🌟 Overview

Moroccan history is rich with centuries of dynasties, cultural turning points, and legendary battles (from the *Battle of Zallaqa* to *Oued El Makhazin*). However, researchers and history enthusiasts frequently encounter two fundamental bottlenecks:
1. **The Academic Archive Barrier**: Critical historical treatises trapped in scanned PDFs, inaccessible digital libraries, or broken university links with zero mobile accessibility.
2. **LLM Hallucination & Citation Void**: Standard AI models invent dates or fuse historical figures without verifiable historical backing.

**TarikhAlHuroob (تاريخ الحروب)** resolves this by combining an automated web scraping pipeline, PDF text extraction, Google Gemini structured extraction, and a high-performance Next.js timeline frontend supporting **4 languages (Arabic, English, French, and Spanish)**.

---

## ⚡ Key Features

- **🛡️ Resilient Web Scraping Engine**: Automated crawling of academic databases with dynamic user-agent rotation, exponential backoff, and IP rate-limit avoidance.
- **📄 Document Text Extraction**: Ingestion of historical papers, digitized book scans, and PDF documents using PyMuPDF and regex sanitization.
- **🧠 Gemini LLM Knowledge Structuring**: Automated historical event extraction into normalized JSON schemas (chronology, bellicose factions, casualties, geographic coordinates, strategic impacts).
- **📌 Paragraph-Level Citations**: Every extracted claim maintains direct links and bibliographic citations to the original academic primary source.
- **🌍 Quad-Lingual Interactive Timeline**: High-performance responsive frontend built with Next.js and TypeScript, fully localized in **Arabic (RTL support)**, English, French, and Spanish.
- **🔍 Full-Text Multi-Filter Search**: Instant faceted search by historical period, empire, key figures, and geographic regions.

---

## 🏗️ Architecture & Pipeline Flow

```
┌─────────────────────────────────┐
│  Academic Repositories & PDFs   │
└────────────────┬────────────────┘
                 │ Web Scraping & PDF Extraction (BeautifulSoup, PyMuPDF)
                 ▼
┌─────────────────────────────────┐
│ Data Sanitization & Cleaning    │ ──► Removal of OCR noise, Arabic diacritics normalization
└────────────────┬────────────────┘
                 │ Prompt Engineering & Structured Output
                 ▼
┌─────────────────────────────────┐
│  Google Gemini AI Engine        │ ──► Extracts verified entities, dates, factions, impacts
└────────────────┬────────────────┘
                 │ JSON Document Storage
                 ▼
┌─────────────────────────────────┐
│  MongoDB Historical Database    │
└────────────────┬────────────────┘
                 │ Next.js API Routes / ISR
                 ▼
┌─────────────────────────────────┐
│  Next.js 14 Interactive UI      │ ──► Quad-lingual Timeline, Event Detail Pages, RTL Support
└─────────────────────────────────┘
```

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| **Frontend Framework** | Next.js 14 (App Router, Server & Client Components) |
| **Language** | TypeScript, React 18 |
| **Styling & UI** | Tailwind CSS, Lucide Icons, Framer Motion animations |
| **Internationalization** | Multi-locale JSON (`ar.json`, `en.json`, `fr.json`, `es.json`) with native RTL |
| **AI / NLP Extraction** | Google Gemini API (Gemini Pro), Custom JSON Structured Prompts |
| **Web Scraping & ETL** | Python 3.10+, Requests, BeautifulSoup4, PyMuPDF |
| **Database** | MongoDB / JSON-LD Data Architecture |

---

## 📁 Directory Structure

```
PFA-Scraping-Morocco-History/
├── Documents/               # Enterprise architecture, Snowflake schemas & UML models
│   ├── Activity Diagram.eapx
│   ├── Snowflake Schema.pdf
│   └── Report v-1.md
├── Frontend/
│   └── my-app/              # Next.js 14 Interactive Timeline Web Application
│       ├── public/          # Historical iconography, maps, and SVG vectors
│       ├── src/
│       │   ├── app/         # Next.js App Router (event/[id], timeline, api)
│       │   ├── components/  # Timeline components, Navbar, Hero, Event cards
│       │   ├── contexts/    # Language, Search, and Timeline contexts
│       │   ├── locales/     # Multilingual dictionaries (ar, en, fr, es)
│       │   └── services/    # Event data services & transformers
│       ├── package.json
│       └── tsconfig.json
├── images/                  # Platform screenshots & timeline previews
└── README.md
```

---

## 🚀 Getting Started

### 1. Running the Interactive Frontend

1. Navigate to the frontend directory:
   ```bash
   cd Frontend/my-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Launch development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 👨‍💻 Authors & Academic Project

- **Iliass Wakkar** ([@iliass-wakkar](https://github.com/iliass-wakkar)) — Full-Stack & System Architecture
- **Mohamed Amine Rochdi** ([@rocmine](https://github.com/rocmine)) — Data Engineering & Scraping Pipelines

*Engineered as an Academic Capstone Project (PFA) in Software Engineering & Applied Data Analytics.*

---

## 📄 License

This repository is open-sourced under the MIT License.