# Lead Form Automation Workflow 📩⚡

This repository contains an **n8n workflow** that automates handling of lead form submissions and classifies leads based on their budget.  

The workflow ensures every lead is **followed up automatically** with the right response and tagged properly in Gmail.

---

## 🚀 Features
- **Form Trigger:** Starts automatically when a new form submission is received.
- **Budget Classification:** Uses a Switch node to route leads by budget.
- **Automated Gmail Responses:**
  - 💰 Low budget → sends tailored Gmail reply + adds "Low budget" label
  - 💸 Medium budget → sends tailored Gmail reply + adds "Medium budget" label
  - 🏦 High budget → sends tailored Gmail reply + adds "High budget lead" label
- **Organized CRM-ready labels** to make follow-up easy.

---

## 🖼️ Workflow Screenshot
![Lead Form Automation](./Lead_form_automation.png)
