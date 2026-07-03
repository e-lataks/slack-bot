# BMO - Slack Bot

BMO is a simple Slack bot built with Node.js and the Slack Bolt framework.

## Features
- `/bmo-ping` – check bot latency and status
- `/bmo-catfact` – get a random cat fact
- `/bmo-joke` – get a random joke
- `/bmo-help` – display available commands

## Tech Stack
- Node.js
- Slack Bolt
- Axios
- dotenv
- Linux + systemd deployment

## Installation
Clone the repository:
```bash
git clone https://github.com/e-lataks/slack-bot.git
cd slack-bot
npm install
```

Create a `.env` file:
```env
SLACK_BOT_TOKEN=your_token
SLACK_APP_TOKEN=your_app_token
```

Run locally:
```bash
node index.js
```

## Deployment
The bot is deployed on a Linux server and runs 24/7 using a `systemd` service.

## Future Plans
- More slash commands
- Database integration
- AI-powered features
- Better command organization
