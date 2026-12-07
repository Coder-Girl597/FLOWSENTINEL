# FlowSentinel

**AI-Powered Centralized Workflow Error Monitoring and Diagnosis**

FlowSentinel is an n8n-based automation project that centralizes the monitoring of workflow failures. When a configured n8n workflow fails, FlowSentinel receives the error details, structures the incident, asks Google's Gemini API to analyse it, sends an email notification, and records the incident in Google Sheets.

The goal is to help users understand workflow failures faster and keep a searchable incident history instead of manually checking each workflow execution.

## Problem

When businesses run multiple automations, a failed workflow can interrupt processes such as order handling, invoice generation, customer registration, or email automation. Finding the failed node, understanding the cause, and keeping a record of the incident can take time.

## Solution

FlowSentinel provides a central error-monitoring workflow that can be assigned as the **Error Workflow** for other n8n workflows. Multiple workflows can send their failure information to the same central monitor.

## How It Works

1. A monitored n8n workflow encounters an unhandled execution error.
2. n8n invokes the configured FlowSentinel error workflow.
3. The Error Trigger receives the failure details.
4. Code nodes normalize the details and prepare a structured prompt.
5. The Gemini API analyses the incident and returns a diagnosis.
6. FlowSentinel sends an email alert through the configured Gmail account.
7. The incident is checked for duplication and saved to the configured Google Sheets incident database.
8. If the Gemini API request fails, a predefined fallback diagnosis is generated and the incident is routed through the fallback recording path.

## Main Workflows

### FS-01 — Central Error Monitor

The central monitoring workflow. It receives error events, creates an incident record, requests AI diagnosis, sends notifications, and saves incidents.

### FS-02 — Test Business Workflow

A demonstration workflow used to generate a controlled failure and verify that FS-01 receives and processes the error. Its deliberate Stop And Error node simulates a workflow failure; it does not cause a real external service outage.

## Main Features

- Centralized error handling for workflows configured to use FS-01.
- Structured incident information, including workflow name, execution ID, failed node, error message, timestamp, and execution link.
- Gemini-powered error categorization and diagnosis.
- Severity assessment and suggested troubleshooting steps.
- Retry-safety guidance. This is advisory and does not automatically retry or repair workflows.
- Email notifications through a connected Gmail account.
- Incident logging in Google Sheets.
- Duplicate checking using the execution ID.
- A fallback diagnosis and recording path when the Gemini API request fails.
- Incident status tracking in the spreadsheet (for example: NEW, INVESTIGATING, and RESOLVED).

## Technology Stack

- **n8n** — workflow automation and error handling
- **Google Gemini API** — AI-based incident analysis
- **Gmail** — email notifications
- **Google Sheets** — incident database
- **JavaScript** — n8n Code node logic

## Architecture Overview

```text
Configured Business Workflows
       |
       | Unhandled execution error
       v
FS-01: Error Trigger
       |
       v
Incident Normalization
       |
       v
Gemini Prompt Builder
       |
       v
Gemini API
       |
       +---- Success ----> Parse AI Diagnosis
       |                         |
       |                         v
       |                    Gmail Alert
       |                         |
       |                         v
       |                  Duplicate Check
       |                         |
       |                         v
       |                  Google Sheets
       |
       +---- API Request Failure
                                 |
                                 v
                       Fallback Diagnosis
                                 |
                                 v
                       Fallback Incident Check
                                 |
                                 v
                       Google Sheets
```

The diagram is a simplified logical view. Refer to the actual n8n workflow exports for the precise node connections and configuration.

## Setup and Usage

This project is built for an n8n environment. It is not a standalone website.

1. Install or run an n8n instance.
2. Import the FS-01 and FS-02 workflow JSON exports from this repository (once added).
3. Create and configure the required credentials in n8n:
   - Google Gemini API key
   - Gmail OAuth2 account
   - Google Sheets OAuth2 account
4. Create a Google spreadsheet for incident records and configure the required sheet and columns.
5. Open each workflow that should be monitored and set **FS-01 — Central Error Monitor** as its **Error Workflow** in workflow settings.
6. Save and activate the workflows as required by your n8n setup.
7. Trigger a test failure in a monitored workflow and verify the email alert and spreadsheet record.

**Important:** FS-02 is a demonstration/test workflow. To monitor another workflow, configure that workflow to use FS-01 as its Error Workflow. FS-01 does not automatically attach itself to every workflow in an n8n instance.

## Configuration and Security

- Create your own API key and OAuth credentials; do not use credentials belonging to the project author.
- Store secrets in n8n credentials or environment variables. Never commit API keys, OAuth tokens, passwords, or private customer data to GitHub.
- Before sharing workflow exports, inspect them and remove any embedded secrets or personal identifiers.
- Use your own Gmail account and Google Sheets spreadsheet when configuring the project.
- Protect the n8n instance and restrict access to its editor and credentials.

## Current Scope and Limitations

This repository describes the current academic prototype.

- Only workflows explicitly configured to use FS-01 are monitored.
- The Error Trigger handles supported workflow execution failures; it does not guarantee detection of every possible issue or every error handled internally by a node.
- Gemini diagnosis depends on API availability and the quality of the error information.
- The Gemini fallback handles an API request failure. It does not provide complete recovery for Gmail or Google Sheets credential failures.
- If Gmail or Google Sheets is unavailable, notification or incident storage may fail.
- FlowSentinel provides diagnosis and recommendations; it does not automatically repair workflows or execute retries.
- The current setup uses configured n8n credentials and a configured spreadsheet. A self-service, multi-customer hosted platform is not included.

## Future Improvements

- Durable local or database queue for incidents when external services are unavailable.
- Recovery and retry mechanisms for failed email and spreadsheet operations.
- Monitoring setup automation and improved customer onboarding.
- A dedicated incident dashboard and reporting.
- More extensive testing for malformed AI responses and downstream integration failures.

## Project Deliverables

The intended project materials include:

- FS-01 and FS-02 n8n workflow exports.
- Project report.
- Project presentation.
- System architecture diagram.
- Screenshots and test evidence.

Workflow exports, diagrams, screenshots, and documents should be added to the repository as they are finalized.

## Academic Project Notice

FlowSentinel is an academic prototype developed to demonstrate centralized n8n error monitoring and AI-assisted incident diagnosis. It should be tested and secured before any production use.

---
