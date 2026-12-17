**# Navy Undersea Cable Repair & ROV Mission AI Agent

## Project Overview
An AI-assisted workflow built using n8n to support undersea cable fault analysis and ROV (Remotely Operated Vehicle) mission planning.

The workflow demonstrates sensor-data validation, marine-zone safety checks, ROV readiness assessment, AI-assisted mission planning, and human review.

## Key Features
- Webhook-based fault alert intake
- Sensor data validation
- Marine zone safety checks
- ROV battery, tether, and system-status validation
- AI-assisted mission planning using Gemini
- Structured output parsing
- Safety critic and human approval workflow
- Mission revision control
- Mission report generation
- Google Sheets mission history

## Technology Stack
- n8n
- Google Gemini
- JavaScript
- Webhooks
- Google Sheets

## Workflow
1. Receive undersea cable fault alert.
2. Validate incoming sensor data.
3. Check marine-zone status.
4. Validate ROV telemetry.
5. Prepare mission-planning inputs.
6. Generate an AI-assisted mission plan.
7. Evaluate safety concerns.
8. Request human review when required.
9. Record mission status and history.

## Important Note
This project is an educational workflow simulation. It does not authorize or execute real subsea operations. Actual missions require qualified human operators, verified engineering data, and appropriate operational approvals.

## Repository Contents
- n8n workflow JSON export
- Project documentation
**
