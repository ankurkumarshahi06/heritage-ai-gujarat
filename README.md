# HeritageAI Gujarat

A polished, responsive heritage management web application for **Ahmedabad's UNESCO Walled City** and **Modhera Sun Temple**, powered by an IBM Granite AI agent simulation.

## ✦ Features

| Page | Description |
|------|-------------|
| **Dashboard** | Heritage overview, stats, visitor trend charts, active conservation alerts |
| **Heritage Explorer** | Deep-dive site cards with history, highlights, timeline, conservation tabs |
| **AI Heritage Guide** | IBM Granite 3.1-powered chat — cultural storytelling, visitor planning, conservation Q&A |
| **Visitor Flow** | Bar/area/pie charts for footfall, demographics, hourly patterns, seasonal advisory |
| **Conservation Monitor** | Zone-level structural, weathering and encroachment risk scores with visual indicators |
| **Conservation Report** | AI-generated PDF-ready conservation assessments with download/copy functionality |

## 🚀 Quick Start

```bash
# 1. Navigate to project folder
cd heritage-ai-gujarat

# 2. Install dependencies  
npm install

# 3. Start development server
npm run dev

# 4. Open in browser
# http://localhost:5173
```

## 🏗 Tech Stack

- **React 18** + **Vite 5** — fast development build
- **React Router v6** — client-side routing
- **Recharts** — visitor flow & conservation charts
- **IBM Granite 3.1** (simulated) — `ibm/granite-3-1-8b-instruct`

## 🤖 IBM Granite Agent

The agent in `src/services/graniteAgent.js` has three logical functions:

1. **`culturalStorytelling`** — Immersive historical narratives about both sites
2. **`visitorRecommendations`** — Personalised itineraries and practical tips
3. **`conservationReport`** — Structured zone-level conservation assessments

Intent is auto-detected from query keywords. To connect to real IBM watsonx.ai:

```js
// Replace simulate* functions with watsonx.ai SDK calls:
import WatsonxAiMlVml_v1 from '@ibm-cloud/watsonx-ai';

const watsonxAiService = WatsonxAiMlVml_v1.newInstance({
  version: '2024-05-31',
  serviceUrl: 'https://us-south.ml.cloud.ibm.com',
});

const response = await watsonxAiService.generateText({
  modelId: 'ibm/granite-3-1-8b-instruct',
  projectId: '<your-project-id>',
  input: prompt,
  parameters: { max_new_tokens: 600, temperature: 0.75 },
});
```

## 📁 Project Structure

```
heritage-ai-gujarat/
├── index.html
├── vite.config.js
├── package.json
└── src/
    ├── main.jsx          # React entry point
    ├── App.jsx           # Router, Sidebar, TopBar layout
    ├── index.css         # Global dark heritage theme
    ├── data/
    │   └── heritageData.js    # All site data, visitor data, conservation metrics
    ├── services/
    │   └── graniteAgent.js    # IBM Granite AI agent (3 functions + intent router)
    └── pages/
        ├── Dashboard.jsx
        ├── HeritageExplorer.jsx
        ├── AIGuide.jsx
        ├── VisitorFlow.jsx
        ├── ConservationMonitor.jsx
        └── ConservationReport.jsx
```

## ⚠️ Data Disclaimer

All visitor statistics, conservation scores, and sensor readings are **simulated** for demonstration purposes and clearly labelled as such throughout the UI. They do not represent actual measurements from these heritage sites.

---

*Built with IBM Bob · HeritageAI Gujarat v1.0*
