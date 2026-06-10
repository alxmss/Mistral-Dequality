# Dequality - AI-Powered MEDDPICC Value Engineering Agent

A modern, single-page web application that transforms raw discovery call notes into structured MEDDPICC deal qualification analysis using Mistral AI.

![Dequality Interface](https://img.shields.io/badge/Status-Active-brightgreen) ![License](https://img.shields.io/badge/License-MIT-blue) ![AI](https://img.shields.io/badge/AI-Mistral%20Large-orange)

## Features

### Input Stage
- **Discovery Call Notes Textarea**: Paste raw, unstructured notes from client conversations
- **Generate Sample Notes**: AI-powered generation of realistic discovery call notes for testing
- **Responsive Layout**: Works on mobile, tablet, and desktop

### Processing Stage
- Real-time API calls to Mistral AI
- Animated loading spinner with typewriter effect
- Progress tracking

### Output Stage - Three Visual Sections

#### 1. Deal Health Scorecard
- **Radial Progress Ring**: Visual gauge showing score 0-100
- **Gradient Design**: Cyan to orange color transition
- **Status Badge**: Color-coded (Green=Qualified, Yellow=Partially, Red=Missing)
- **Executive Rationale**: AI-generated deal assessment
- **Next Best Actions**: 2-3 actionable recommendations

#### 2. MEDDPICC Matrix
- **4x2 Grid of Cards**: All 8 MEDDPICC pillars
- **Interactive Cards**: Hover effects with border highlights
- **Status Badges**: Color-coded per pillar
- **Summary & Evidence**: Concise analysis with supporting quotes

#### 3. Executive Value Brief
- **Copyable Email Template**: Formatted for C-level sponsors
- **One-Click Copy**: Flash feedback on successful copy
- **Mistral Differentiators**: Pre-highlighted value props (data sovereignty, open-weights, private cloud)

## Quick Start

### Option 1: Open Directly
Simply open `index.html` in your browser. No server required.

### Option 2: Local Server
```bash
cd Dequality
python -m http.server 8000
# Or with Node.js:
npx serve
```

Then open `http://localhost:8000` in your browser.

## Configuration

1. **Get a Mistral API Key**
   - Sign up at [Mistral AI](https://mistral.ai)
   - Navigate to API Keys in your account settings
   - Copy your API key

2. **Configure the App**
   - Click into the "API Configuration" panel at the top
   - Paste your Mistral API key
   - Select your preferred model (Mistral Large recommended)
   - Your key is saved to browser localStorage for convenience

## Usage

### Generate Sample Notes
1. Click "Generate Sample Notes"
2. Mistral AI creates realistic discovery call notes
3. Review and edit as needed

### Analyze a Deal
1. Paste your discovery call notes (or use generated sample)
2. Click "Analyze Deal"
3. Wait for AI processing (typically 5-15 seconds)
4. Review the three output sections:
   - Deal Health Scorecard
   - MEDDPICC Matrix
   - Executive Value Brief

### Copy Executive Brief
1. Scroll to the Executive Value Brief section
2. Click "Copy Brief to Clipboard"
3. Paste into your email client

## API Integration Details

### Endpoint Used
```
POST https://api.mistral.ai/v1/chat/completions
```

### Request Structure
```json
{
  "model": "mistral-large-latest",
  "messages": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "..."}
  ],
  "temperature": 0.3,
  "max_tokens": 4000,
  "response_format": {"type": "json_object"}
}
```

### Prompts

#### Sample Notes Generation
Generates realistic B2B SaaS discovery call notes with:
- Company name and contact
- Pain points and challenges
- Budget information
- Technical requirements
- Decision process
- Competition
- Timeline/urgency

#### MEDDPICC Analysis
Structured JSON output with:
- 8 MEDDPICC pillars (metrics, economic_buyer, decision_criteria, decision_process, paper_process, implicated_pain, champion, competition)
- Each with: status, summary, evidence
- Deal health: score (0-100), rationale, next_best_actions
- Executive brief: email template components

## Technology Stack

- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **Styling**: [Tailwind CSS](https://tailwindcss.com) via CDN
- **Fonts**: Inter from Google Fonts
- **AI**: [Mistral AI](https://mistral.ai) Large model
- **Icons**: SVG inline icons
- **No Build Step**: Single HTML file, no compilation needed

## Color Scheme

| Element | Color | Hex | Tailwind |
|---------|-------|-----|---------|
| Background | Deep Slate | #0f172a → #1e293b | slate-900 → slate-800 |
| Primary Accent | Cyan | #00d4ff | cyan-400/500 |
| Secondary Accent | Orange | #ff6b35 | orange-500 |
| Cards | Glass | rgba(30, 41, 59, 0.8) | slate-800/50 |
| Text Primary | White | #ffffff | white |
| Text Secondary | Slate Gray | #94a3b8 | slate-400 |

## Status Badge Colors

| Status | Background | Text | Border |
|--------|------------|------|--------|
| Qualified | Green 500/20% | Green 400 | Green 500/30% |
| Partially Qualified | Yellow 500/20% | Yellow 400 | Yellow 500/30% |
| Missing | Red 500/20% | Red 400 | Red 500/30% |

## MEDDPICC Framework

MEDDPICC is an enterprise sales qualification framework:

- **M**etrics - Quantifiable business impact
- **E**conomic Buyer - Person with budget authority
- **D**ecision Criteria - Requirements for vendor selection
- **D**ecision Process - How the decision will be made
- **P**aper Process - Procurement and legal procedures
- **I**mplicated Pain - Business problem being solved
- **C**hampion - Internal advocate
- **C**ompetition - Alternative solutions being considered

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge

Requires:
- JavaScript enabled
- Clipboard API access (for copy functionality)
- Fetch API (for Mistral API calls)

## Security Notes

- **API Key Storage**: Saved in browser localStorage only
- **No Backend**: All API calls are client-side (CORS allowed by Mistral)
- **HTTPS**: Always use HTTPS when entering API keys
- **Clear Cache**: Clear browser storage to remove saved API keys

## Troubleshooting

### API Connection Issues
1. Verify your API key is correct
2. Check for typos in the key
3. Ensure you have credits remaining on your Mistral account
4. Try a different browser

### JSON Parsing Errors
1. The app will attempt to extract JSON from the response
2. If consistent errors, try lowering temperature to 0.1
3. Ensure your prompt generates valid JSON

### No Response
1. Check browser console for errors (F12)
2. Verify CORS isn't blocked
3. Try refreshing the page

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

MIT License - Feel free to use, modify, and distribute.

## Acknowledgments

- Powered by [Mistral AI](https://mistral.ai)
- Styled with [Tailwind CSS](https://tailwindcss.com)
- Fonts by [Google Fonts](https://fonts.google.com)

---

**Built for enterprise sales teams by AI-powered value engineering.**
