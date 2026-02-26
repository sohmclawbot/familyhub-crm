# FamilyHub CRM

A Salesforce-like CRM for managing family relationships, conversations, action items, and automated birthday communications.

## Features

- **Family Contacts** - Profile management for each family member with preferences, birthdays, and notes
- **Conversation Logging** - Track all interactions (calls, texts, in-person) with timestamps and summaries
- **Case/Takeaway System** - Action items extracted from conversations (like Salesforce cases)
- **AI Insights** - Real AI-powered suggestions for next best actions and talking points
- **Birthday Marketing** - Automated birthday email campaigns with Gmail draft integration
- **GitHub Pages Ready** - Deploys instantly to any GitHub Pages endpoint

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/familyhub-crm.git
   cd familyhub-crm
   ```

2. **Customize for your family:**
   - Edit `index.html` to add your family members in the sample data
   - Update the default contact information

3. **Deploy to GitHub Pages:**
   - Go to Settings → Pages → Build from `main` branch
   - Your app will be live at `https://YOUR_USERNAME.github.io/familyhub-crm/`

## Configuration

### Gmail API Setup (for email drafts)

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable the Gmail API
4. Create OAuth 2.0 credentials (Web application)
5. Add your GitHub Pages URL to authorized JavaScript origins
6. Copy the Client ID into the app settings

### AI API Setup

1. Get an API key from [OpenAI](https://platform.openai.com/api-keys) or [Anthropic](https://console.anthropic.com/)
2. Enter your API key in the app settings panel

## Data Storage

All data is stored locally in your browser's `localStorage`. No server required — your family data never leaves your device.

## Tech Stack

- Vanilla HTML/CSS/JavaScript
- Gmail API for email drafts
- OpenAI/Anthropic API for AI insights
- LocalStorage for persistence

## License

MIT

---

Built with ❤️ for family
