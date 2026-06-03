# Corporate Gmail Performance Tracker

An enterprise-grade workflow automation built in **n8n** that audits daily team email activity, dynamically classifies message types using custom JavaScript, calculates precise agent response times, and logs core performance metrics into Google Sheets for KPI tracking and SLA monitoring.

## 🚀 Features

- **Automated Daily Audits:** Triggers every morning at 8:00 AM to scan the past 24 hours of sent mail.
- **Intelligent Email Classification:** Uses JavaScript regex parsing to categorize outbound emails into *New*, *Reply*, or *Forward*.
- **Precise Response Time Calculation:** Cross-references message IDs within Gmail threads to calculate the exact duration (hours/minutes) between a customer's inquiry and an agent's response.
- **Clickable Audit Trail:** Generates direct deep-links to specific Gmail threads for easy quality assurance checks.
- **Centralized Logging:** Appends clean, scannable data directly to Google Sheets for reporting.

## 🛠️ Tech Stack & Integrations

- **Automation Engine:** n8n
- **Languages:** JavaScript (ES6+ for data manipulation and regex parsing)
- **APIs & Tools:** Gmail API (OAuth2), Google Sheets API, Google Threads Metadata