#  AI Sales Automation & Lead Intelligence Agent

AI-powered workflow that analyzes leads, prioritizes them, and automates personalized follow-up emails using n8n and LLMs.

---

##  Overview

This project automates the end-to-end sales follow-up pipeline — from ingesting lead data to AI-driven prioritization and communication. It helps teams focus on high-value leads by intelligently identifying inactive users and triggering context-aware follow-ups.

---

##  Demo & Preview

### ▶ Demo Video

[Watch the full workflow demo](https://www.youtube.com/watch?v=VHjU9WBbyMo)

###  Workflow Architecture

![AI Sales Automation Workflow](./screenshots/workflow.png)

---

##  Key Features

*  **Automated Data Aggregation**
  Fetches and combines sales and email activity data from multiple sources

* **AI-Powered Lead Analysis**
  Uses LLMs to evaluate lead engagement and behavior

*  **Priority-Based Routing**
  Classifies leads into High, Medium, and Low priority

*  **Automated Email Follow-ups**
  Sends targeted follow-up emails based on lead priority

*  **Dynamic Message Generation**
  AI generates personalized high-priority email content

*  **Activity Logging & Tracking**
  Logs follow-ups for monitoring and future analysis

---

##  Workflow Breakdown

1. **Trigger:** Daily scheduled workflow execution
2. **Data Collection:** Fetch sales data + check email activity
3. **Data Processing:** Combine sources and filter inactive leads
4. **AI Analysis:** LLM analyzes leads and assigns priority
5. **Routing:** Leads split into High / Medium / Low categories
6. **Execution:**

   * High → AI-generated personalized email
   * Medium → Standard follow-up
   * Low → Basic follow-up
7. **Logging:** Store follow-up activity for tracking

---

##  Tech Stack

* **n8n** – Workflow orchestration
* **OpenRouter (LLMs)** – AI analysis & content generation
* **Gmail / SMTP** – Email automation
* **Google Sheets / Database** – Data storage & logging

---

##  Project Structure

```bash
.
├── workflow.json          # Exported n8n workflow
├── README.md              # Project documentation
└── screenshots/
    └── workflow.png       # Workflow preview image
```

---

##  Setup & Usage

1. Import `workflow.json` into your n8n instance
2. Configure credentials:

   * Email provider (Gmail/SMTP)
   * OpenRouter API key
   * Data source (Google Sheets or DB)
3. Customize workflow logic (timing, filters, conditions)
4. Activate the workflow

---

##  Use Cases

* Sales pipeline automation
* Lead engagement tracking
* Cold outreach follow-ups
* CRM workflow enhancement

---

##  Future Improvements

* CRM integrations (HubSpot, Salesforce)
* Advanced AI lead scoring models
* Multi-channel follow-ups (WhatsApp, SMS)
* Analytics dashboard

---

##  Disclaimer

This project is for demonstration purposes. Ensure secure handling of credentials and compliance with email regulations before using in production.

---

