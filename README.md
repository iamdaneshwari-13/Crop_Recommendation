# 🌾 AgriSmart Crop Recommender
<img width="720" height="1176" alt="WhatsApp Image 2026-07-22 at 16 17 17" src="https://github.com/user-attachments/assets/9ca40296-4e4f-4a8c-a287-db6d15a8fde6" />

> **ML-powered precision agriculture platform** recommending optimal crops based on soil nutrients, real-time weather data, and agronomic analytics with PDF export and history tracking.

---

## 📸 Key Features

* **🤖 Machine Learning Crop Engine**: Analyzes soil parameters ($N$, $P$, $K$, $pH$) and weather metrics ($Temperature$, $Humidity$, $Rainfall$) against benchmark profiles to calculate top match crops with confidence percentages.
* **🌡️ Real-Time Weather API**: Integrates with Open-Meteo & Nominatim geocoding to automatically fetch ambient temperature and humidity via GPS location or city search.
* **🤖 Integrated Gemini AI Agronomist**: Live chat and tailored advice powered by Server-Side Gemini API (`@google/genai`).
* **📄 PDF Report Export**: Export detailed agronomic recommendations, customized fertilizer plans, and cultivation guidelines to PDF via `jsPDF`.
* **📊 Multi-Farmer Account Management**: Pre-configured demo profiles and account switcher with persistent local storage.
* **⚡ Modern Tech Stack**: Built with React 19, TypeScript, Vite, Express, Tailwind CSS v4, and Lucide Icons.

---

## 🛠️ Tech Stack & Dependencies

### **Frontend & UI**
* **Framework**: React 19 + TypeScript + Vite
* **Styling**: Tailwind CSS v4 (`@tailwindcss/vite`)
* **Icons & Animation**: `lucide-react`, `motion`
* **PDF Engine**: `jspdf`, `html2canvas`

### **Backend & AI**
* **Server**: Express.js with `tsx` / `esbuild`
* **AI Model**: `@google/genai` (Server-Side Gemini Integration)
* **Weather API**: Open-Meteo API & OpenStreetMap Nominatim

---

## 📁 Project Structure

```text
.
├── metadata.json           # Platform metadata and API capability settings
├── package.json            # Project dependencies and script runner
├── server.ts               # Express API server with Gemini AI endpoints
└── src/
    ├── types.ts            # TypeScript interfaces (Soil, Crop, Prediction, Weather)
    ├── lib/
    │   ├── cropMlEngine.ts # ML crop profile benchmarks & distance matching algorithm
    │   ├── db.ts           # Local storage adapter & sample soil presets
    │   ├── pdfExporter.ts  # jsPDF agronomic report generator
    │   └── weatherApi.ts   # Open-Meteo & Nominatim API client
    └── components/
        ├── Navbar.tsx      # Navigation & live weather badge
        ├── DashboardView.tsx # Analytics dashboard & quick presets
        ├── PredictionForm.tsx # Nutrient & climate diagnostic form
        └── FarmerAuthModal.tsx # Farmer account management modal
