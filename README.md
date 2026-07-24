🗓️ Telegram Google Calendar AI Agent
An automated, AI-powered assistant that manages your Google Calendar directly through Telegram using natural language (text or voice notes). Built with n8n and powered by Gemini 2.5 Flash, this agent eliminates scheduling friction so you can organize your day on the go.

✨ Key Features
🗣️ Voice & Text Support: Send a quick voice memo or a simple text message to effortlessly manage your schedule.

⚡ Hands-Free Scheduling: Create, update, or delete calendar events instantly without opening a calendar app.

🌍 Timezone Intelligence: Automatically handles local timezone offsets and understands relative dates (e.g., "next Mon").

✅ Smart Confirmations: Receive clear, plain-language updates as soon as your event is set.

🛠️ Tech Stack
Workflow Automation: n8n

AI & Transcription: Gemini 2.5 Flash

Integrations: Telegram Bot API, Google Calendar API

🚀 Getting Started
Follow these steps to set up and run your own Calendar Agent using the provided workflow JSON.

Prerequisites
An self-hosted or cloud-hosted n8n instance.

A Telegram Bot (create one via @BotFather).

A Google Account with Google Calendar access.

A Google Gemini API Key (for Gemini 2.5 Flash).

Installation & Setup
Clone or Download: Clone this repository or download the workflow JSON file.

Import Workflow:

Open your n8n dashboard.

Click on Workflows -> Import from File.

Select the JSON file included in this repository.

Configure Credentials:

Telegram Bot API: Add your Telegram Bot Token.

Google Calendar OAuth2: Connect your Google account to grant calendar permissions.

Google Gemini API: Add your API key for the Gemini node.

Activate Workflow: Toggle the workflow status to Active in n8n.

💡 Usage
Open your Telegram bot chat and start managing your calendar naturally:

"Schedule a meeting with Sarah tomorrow at 3 PM."

(Send a voice note): "Remind me to buy groceries next Monday morning."
