# Business Idea Validator

Enter any business idea and get a detailed validation report. Zero API, zero backend — pure HTML, CSS, and JavaScript with 51 pre-loaded industry benchmarks.

[![Built with OpenCode](https://img.shields.io/badge/Built%20with-OpenCode-1C1917?style=flat-square)](https://opencode.ai)

---

## How It Works

1. Type a business idea (e.g., "AI Automation Agency" or "Cloud Kitchen in Karachi")
2. The system matches your idea against 51 industry benchmarks using keyword pattern matching
3. Generates a validation report with market size, startup cost, competition level, success rate, timeline, risk level, and recommendations

---

## Features

- 51 pre-loaded industry categories (e-commerce, food, tech, services, manufacturing, and more)
- Detailed report: market size, startup cost range, competition analysis, success rate, timeline
- Key success factors and common failure risks
- Risk-level assessment (Low / Medium / High / Very High)
- Smart recommendation based on risk and success rate
- Responsive design — works on mobile and desktop

---

## How to Customize

### Add More Industries

Edit `industry-data.json`. Each entry follows this structure:

```json
{
  "id": 1,
  "name": "AI Automation Agency",
  "keywords": ["ai automation", "agency", "automation service"],
  "market_size_local": "PKR 5B+",
  "startup_cost_min_pkr": 30000,
  "startup_cost_max_pkr": 200000,
  "competition_level": "Medium",
  "success_rate_pct": 60,
  "estimated_timeline": "2-4 months",
  "risk_level": "Low",
  "key_success_factors": ["Technical skills", "Niche focus"],
  "common_failure_risks": ["Pricing too low", "Scope creep"],
  "description": "Description of the industry"
}
```

### Change Visual Identity

Edit CSS custom properties in `index.html`:

```css
:root {
  --primary: #1C1917;
  --accent: #A16207;
  --bg: #FAFAF9;
}
```

---

## Architecture

```
/
├── index.html             Main validator interface
├── industry-data.json     51 industry benchmarks
└── README.md
```

**Tech Stack:** HTML5, CSS3, JavaScript, JSON — zero dependencies.

---

## Important Notes

- Results are based on pre-loaded industry averages, not real-time market research
- The tool uses keyword pattern matching — specificity improves accuracy
- No data is collected or stored. Everything runs client-side.
- Free to use and customize for any purpose.

---

## About the Developer

**Abeer Nasir** — Generative AI Specialist & AI Agent Developer
- [LinkedIn](https://linkedin.com/in/abeer-nasir-3052b628a)
- Karachi, Pakistan

Built with OpenCode.
