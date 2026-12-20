# 🌱 Crop & Market Advisor for Farmers

An AI-powered agricultural assistance system built using **n8n automation** and integrated with Telegram to help farmers make informed farming decisions.

## 📌 Project Overview

Crop & Market Advisor is an intelligent automation solution designed to provide farmers with accessible and timely agricultural information through a Telegram chatbot.

Farmers can interact with the bot using simple messages and receive useful information related to weather conditions, crop recommendations, farming assistance, alerts, and market prices.

The system uses automated workflows to process farmer queries and deliver relevant responses, making agricultural information easier to access.

## 🎯 Problem Statement

Farmers often face difficulties accessing timely and reliable information about weather conditions, crop selection, farming practices, and market prices.

Lack of easily accessible information can affect farming decisions, crop productivity, and profitability.

## 💡 Proposed Solution

Crop & Market Advisor provides a centralized Telegram-based assistant that automates agricultural information services through interconnected n8n workflows.

Farmers can ask questions in a conversational manner and receive relevant assistance without navigating multiple platforms.

## ✨ Key Features

### 1. 🌦️ Weather Information
Provides weather updates and forecasts to help farmers plan agricultural activities.

### 2. 🌾 Crop Recommendations
Provides crop-related suggestions based on available farmer information, including crop details and soil type.

### 3. 📍 Location Assistance
Uses location information to provide relevant location-based agricultural assistance.

### 4. 🔔 Automated Alerts
Provides alerts based on configured conditions to help farmers stay informed about important farming-related updates.

### 5. 🌐 Multilingual Support
Enables farmers to interact with the system in different languages, making the platform more accessible.

### 6. 📊 Market Price Estimation
Provides estimated agricultural market prices to help farmers understand potential selling values and make informed decisions.

## 🛠️ Technologies Used

- **n8n** – Workflow automation and orchestration
- **Telegram Bot API** – Farmer interaction interface
- **Google Sheets** – Farmer information and conversation data storage
- **Google Gemini / LLM** – AI-powered query processing and responses
- **Weather API** – Weather information retrieval
- **HTTP Request Nodes** – External API integration
- **AI and Automation** – Intelligent processing and workflow execution

## ⚙️ System Architecture

The system follows a modular workflow architecture.

1. Farmer sends a query through Telegram.
2. The main n8n workflow receives and processes the message.
3. The query is directed to the relevant workflow.
4. The selected workflow retrieves or processes the required information.
5. AI-based processing is used where required.
6. The response is delivered to the farmer through Telegram.

## 🔄 Workflow Modules

- Main Workflow – Handles incoming messages and coordinates other workflows.
- Weather Workflow – Retrieves weather information.
- Recommendation Workflow – Processes crop-related recommendations.
- Location Workflow – Handles location-based assistance.
- Alert Workflow – Manages automated alerts.
- Market Price Workflow – Handles agricultural market price estimation.
- Multilingual Support – Helps process and respond to queries in different languages.

## 🚀 Getting Started

### Prerequisites

- n8n (local installation or cloud instance)
- Telegram Bot Token
- Google Sheets account and API credentials
- Required API credentials for weather and AI services

### Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/crop-market-advisor.git
   ```

2. Navigate to the project directory:

   ```bash
   cd crop-market-advisor
   ```

3. Open your n8n instance.

4. Import the workflow JSON files into n8n.

5. Configure the required credentials:
   - Telegram Bot API
   - Google Sheets
   - Weather API
   - AI/LLM provider

6. Update the required workflow parameters and connect the relevant workflows.

7. Activate the main workflow and test the Telegram bot.

**Note:** API credentials and tokens must be configured separately. Never upload private credentials to GitHub.

## 📂 Project Structure

```text
crop-market-advisor/
│
├── workflows/
│   ├── main-workflow.json
│   ├── weather-workflow.json
│   ├── recommendation-workflow.json
│   ├── location-workflow.json
│   ├── alert-workflow.json
│   └── market-price-workflow.json
│
├── data/
│   └── sample-farmer-data.csv
│
├── screenshots/
│
├── README.md
├── .gitignore
└── LICENSE
```

*The filenames above are suggested. Adjust them to match your actual exported workflow files.*

## 🔮 Future Enhancements

- Integration with additional agricultural data sources.
- More accurate and location-specific crop recommendations.
- Improved market price forecasting.
- Voice-based interaction for farmers.
- Enhanced regional language support.
- Integration with additional government agricultural services.

## 👩‍💻 Project Purpose

This project demonstrates how AI and workflow automation can be combined to develop practical solutions for real-world agricultural challenges.

---

**Built with ❤️ using n8n, AI, and automation to support smarter farming.**
