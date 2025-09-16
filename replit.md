# FunPay Cardinal Bot - Replit Setup

## Project Overview
This project is **FunPay Cardinal** (v0.1.16.6) - a Russian Telegram bot designed to automate operations on FunPay, a gaming marketplace. The bot provides automated features like:

- Auto-delivery of digital products
- Auto-response to customer messages 
- Automatic lot raising/bumping
- Order management and notifications
- Telegram control panel

## Project Architecture
- **Language**: Python 3.11
- **Main Entry**: `main.py` - Initializes and runs the Cardinal bot
- **Core Module**: `cardinal.py` - Main bot logic and FunPay API integration
- **Configuration**: INI format configs in `configs/` directory
- **Bot Framework**: Custom FunPayAPI wrapper with Telegram bot integration

## Current Setup Status
✅ Python 3.11 installed  
✅ All dependencies installed from requirements.txt  
✅ Configuration files created with proper INI format (colon delimiters)  
✅ Workflow configured to run the bot application  
✅ Console output verified - application starts correctly  

## User Requirements for Full Setup
To run this bot, users need to:

1. **FunPay Golden Key**: Get the `golden_key` token from their FunPay account (via EditThisCookie browser extension)
2. **Telegram Bot Token**: Create a bot via @BotFather with username starting with "funpay"
3. **Password**: Set a secure password for bot authentication

## Configuration Files
- `configs/_main.cfg` - Main configuration (colon-delimited INI format)
- `configs/auto_delivery.cfg` - Auto-delivery settings
- `configs/auto_response.cfg` - Auto-response commands

## Recent Changes (2025-09-16)
- Imported project from GitHub
- Fixed configuration file format (changed from = to : delimiters)
- Added missing configuration parameters
- Set up Replit workflow for console application
- Verified application starts and detects missing credentials correctly

## Project Structure
```
/
├── FunPayAPI/          # Custom FunPay API wrapper
├── tg_bot/            # Telegram bot modules
├── Utils/             # Utility functions and config loaders
├── locales/           # Internationalization (ru, en, uk)
├── configs/           # Configuration files
├── main.py           # Application entry point
├── cardinal.py       # Core bot logic
└── requirements.txt  # Python dependencies
```

## User Preferences
- Console application (no frontend)
- Russian language interface
- Requires external API credentials
- Designed for continuous operation