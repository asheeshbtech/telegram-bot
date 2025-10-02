# Telegram Bot (Python)

## Setup
1. Create a new bot via [BotFather](https://t.me/BotFather) on Telegram.  
   - Use `/newbot` command and get the **API Token**.  

2. Clone this project and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create an environment variable with your token:
   ```bash
   export TELEGRAM_BOT_TOKEN="YOUR_TOKEN_HERE"
   ```
   (On Windows: `set TELEGRAM_BOT_TOKEN=YOUR_TOKEN_HERE`)

4. Run the bot:
   ```bash
   python bot.py
   ```

5. Open Telegram and search your bot username, then start chatting!

## Features
- `/start` → Greets the user  
- `/help` → Shows available commands  
- `/echo <msg>` → Replies with the same message  
- `/ai <question>` → Placeholder for AI integration
