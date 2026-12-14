# Harbourline Realty frontend — capstone preview

Open index.html locally. For Vercel, import a repository containing index.html, select Other/no framework, and use the repository root as the static output (no build command needed). No deployment has been performed. Do not use real customer data in this demo.

## n8n integration contract (proposed, confirm with backend team)
Set WEBHOOK_URL in index.html to the team’s publicly reachable HTTPS production Webhook (POST). Browser sends application/json with the following ten string keys. Backend must validate inputs, permit the approved website origin (including CORS preflight as needed), and return HTTP 2xx with JSON {"success":true} only after durable capture. No secret credentials belong in frontend code. Public endpoint needs abuse protection; backend should prevent spreadsheet formula injection and duplicate records. Do not enable live submissions before joint testing.

| JSON key | Google Sheets suggested column | Required in frontend |
|---|---|---|
| name | Full name | Yes |
| email | Email address | Yes |
| phone | Phone number | No |
| interest | Interest | Yes |
| city | City | Yes |
| province | Province or territory | Yes |
| property_type | Property type | Yes |
| budget | Budget range (CAD) | No |
| timeline | Timeline | Yes |
| message | Additional requirements | No |

Backend owns lead ID, submission timestamp, priority, priority reason, assigned agent, lead status, last contact date, next follow-up date, deduplication, human review and sending, and follow-up. FAQ is static; live RAG requires separate team approval and backend integration. No Google Apps Script required.

## Test before release
Check navigation, mobile layout, all ten fields, all 13 provinces/territories, nine requested property types and five timelines, FAQ expansion, invalid email and required fields, demo submission. With team: test successful capture, failure response, timeout, duplicates and exact Google Sheets mapping using fictional data. No live messages without agent review and sending.

Property imagery is AI-generated, illustrative, and embedded in index.html; no external image service is needed.
