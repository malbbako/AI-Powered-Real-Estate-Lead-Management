# AI-Powered Real Estate Lead Management & Qualification System

## Project Overview

This project demonstrates an AI-powered workflow automation system designed to help real estate businesses capture, organise, qualify, and follow up with prospective customers.

The system receives customer enquiries through a webhook, validates and processes the submitted information, checks for duplicate leads, and uses Google Gemini AI to analyse each new enquiry.

Customer records and AI-generated assessments are stored in Google Sheets, while Telegram and Gmail provide automated notifications and customer communication.

**Project type:** Portfolio demonstration  
**Industry:** Real Estate  
**Automation platform:** n8n

## Business Problem

Real estate businesses may receive customer enquiries through websites, online forms, and other digital channels.

Manually processing these enquiries can lead to:

- Delayed responses to prospective customers.
- Duplicate customer records.
- Poor organisation of customer information.
- Difficulty identifying leads requiring urgent attention.
- Inconsistent follow-up communication.

This project demonstrates how workflow automation and AI can help address these operational challenges.

## Proposed Solution

The system automates the lead management process:

1. Captures customer enquiries through an n8n webhook.
2. Validates and transforms incoming customer information.
3. Checks Google Sheets for existing customer records.
4. Routes duplicate and new enquiries through separate branches.
5. Uses Google Gemini AI to assess buying intention and follow-up priority.
6. Generates a structured AI summary and recommended next action.
7. Saves customer information and AI analysis in Google Sheets.
8. Sends internal notifications through Telegram.
9. Sends customer acknowledgement emails through Gmail.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI lead analysis |
| Google Sheets | Lead database |
| Telegram Bot API | Internal notifications |
| Gmail | Customer email communication |
| Webhooks | Lead data intake |

## Workflow Architecture
![AI Real Estate Lead Management Architecture](documentation/workflow-architecture.png)
```text
Customer Enquiry
       |
       v
   n8n Webhook
       |
       v
Data Validation
       |
       v
Google Sheets Lookup
       |
       v
 Duplicate Check
       |
   +---+---+
   |       |
   v       v
Duplicate  New Lead
   |       |
   v       v
Telegram  Gemini AI
Alert       |
            v
       Structured AI
          Analysis
            |
            v
        Merge Data
            |
            v
       Google Sheets
            |
            v
      Priority Check
        /       \
       v         v
  High Priority  Normal
   Notification Follow-up
            |
            v
       Gmail Confirmation
```

*The diagram represents the intended logical flow. Actual node connections and notification placement may differ slightly depending on the final n8n implementation.*
![Workflow Architecture](./documentation/workflow-architecture.png)

## AI Analysis

Google Gemini analyses each new enquiry and returns structured JSON containing:

- `buying_intention`: High, Medium, or Low.
- `follow_up_priority`: High, Medium, or Low.
- `summary`: A short description of the customer's needs.
- `recommended_action`: Suggested next action for the sales team.

The AI is instructed not to assume that a high budget automatically means a customer is ready to purchase.

AI-generated assessments are recommendations and should be reviewed by the sales team.

## Duplicate Detection

The workflow uses Google Sheets to look for an existing email address before processing a new enquiry.

- Existing email: route to the duplicate notification branch.
- No matching email: route to new-lead processing.

The no-match case requires the Google Sheets lookup to preserve an empty output item so that the IF node can evaluate the result. The original lead data must also be preserved for subsequent processing.

## Data Stored

The Google Sheet includes:

- Customer Name
- Email
- Phone
- Property Interest
- Budget
- Lead Category
- Date Received
- Buying Intention
- Follow-up Priority
- AI Summary
- Recommended Action

## Testing

The workflow has been exercised using synthetic customer records.

Test scenarios include:

| Test case | Expected behaviour |
|---|---|
| Existing email | Detect duplicate and notify |
| New high-budget enquiry | Analyse and save new lead |
| New standard enquiry | Analyse and save new lead |
| Email communication | Send customer acknowledgement |

The duplicate lookup's no-match behaviour should be retested after the Always Output Data configuration is finalised.

## Security Considerations

- Credentials are stored in n8n's credential manager.
- API keys and bot tokens must not be committed to source control.
- Synthetic data is used for demonstrations.
- Webhook authentication should be enabled before public deployment.
- Customer data should be protected through appropriate access controls.
- AI recommendations should not replace human business decisions.

## Future Improvements

Potential enhancements include:

- A web-based sales dashboard.
- CRM integration.
- Lead scoring based on configurable business rules.
- Automated follow-up reminders.
- Error handling and retry workflows.
- Execution monitoring and reporting.
- More robust duplicate detection using enquiry identifiers and time windows.

## Portfolio Disclaimer

This is a self-developed portfolio demonstration intended to showcase practical skills in workflow automation, API integration, AI-assisted data processing, and business process improvement.

It is not presented as a production deployment for a real estate client.

## Skills Demonstrated

- Workflow automation with n8n
- Webhook integration
- API integration
- Data validation and transformation
- Google Sheets integration
- AI integration with Google Gemini
- Structured JSON output
- Conditional workflow routing
- Duplicate detection
- Automated notifications
- Business process automation
