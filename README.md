# ai-certtrack
CertTrack is an AI-powered certification tracker that automatically scans, verifies, and tracks professional certifications using Azure AI Foundry and Angular. Instead of manually updating spreadsheets or chasing team members for screenshots, users simply upload a certificate PDF or paste a verification URL — and the system handles the rest.

# Features
⤷ AI-powered scanning — Upload a PDF or paste a Microsoft Learn / Credly URL and CertTrack extracts all certification details automatically
⤷ Zero manual entry — No typing cert names, dates, or credential IDs — the AI reads it all
⤷ Personal tracker — Each user sees all their active, expiring, and expired certifications at a glance
⤷ Team dashboard — View the entire team's certification portfolio in one place
⤷ Expiry alerts — Automated email and Teams notifications before certifications expire
⤷ Microsoft SSO — Sign in with your existing Microsoft work or personal account
⤷ Multi-provider support — Handles Microsoft, AWS, Google, CompTIA, and Credly-issued certifications

# Tech Stack 

# Frontend
⤷  The frontend is built with Angular 17+ using standalone components and Angular signals for state management. Authentication is handled by MSAL Angular, which integrates with Microsoft Entra ID to provide single sign-on using a Microsoft work or personal account — no separate login system needed. The app is deployed and hosted on Azure Static Web Apps, which provides a global CDN, free SSL, and automatic CI/CD from GitHub Actions on every push to main.

# AI layer
⤷ The intelligence behind CertTrack lives in Azure AI Foundry, which orchestrates the entire certificate scanning pipeline. When a PDF is uploaded, Azure Document Intelligence reads the document structure and extracts the raw text — it understands headers, tables, key-value pairs, and signatures out of the box. That extracted text is then passed to GPT-4o mini, deployed inside AI Foundry, which validates the data, identifies the certification issuer, normalizes field names, and returns a clean structured JSON object ready to be stored. GPT-4o mini was chosen over the full GPT-4o model because certificate extraction is a structured task that doesn't require the full model's reasoning power — and it keeps running costs near zero for a portfolio project.

# Backend
⤷ The backend is a set of serverless Azure Functions written in TypeScript on Node.js 22 LTS, running on the Consumption plan so there are no charges when the app is idle. Three functions power the core workflow: cert-scan receives the uploaded file and saves it to Blob Storage, cert-verify calls the AI pipeline and writes the resulting record to Cosmos DB, and cert-notify runs on a daily schedule to check for expiring certifications. All traffic from the Angular frontend flows through Azure API Management, which validates JWT tokens from Entra ID, enforces rate limiting, and routes requests to the correct function — meaning the Functions themselves are never exposed directly to the internet.

# Data
⤷ Certificate PDF files are stored as binary objects in Azure Blob Storage inside a private container called cert-uploads. The structured certification records — cert name, issuer, credential ID, expiry date, holder name, status, and a blobUrl linking back to the physical file — are stored in Azure Cosmos DB using the NoSQL API on Serverless capacity mode. The Cosmos DB container is partitioned by userId, which means all of a single user's records are physically co-located and can be queried with a single cheap read operation.

# Auth & identity
⤷ Microsoft Entra ID handles all authentication and authorization. Users sign in with their Microsoft account via MSAL and receive a JWT token that is attached to every API request. Role-based access control defines three roles — Member, Team Lead, and Admin — with different levels of visibility into the team dashboard. All API keys, connection strings, and service credentials are stored exclusively in Azure Key Vault, and the Azure Functions access them at runtime using a system-assigned managed identity — no hardcoded secrets anywhere in the codebase.

# Notifications & monitoring
⤷ Azure Logic Apps runs a scheduled workflow every day that queries Cosmos DB for certifications expiring within 30 days and sends email alerts via the Office 365 connector, with a follow-up urgent alert at 7 days. Application performance, errors, and request telemetry are tracked end-to-end by Azure Application Insights, which was configured with managed identity authentication during the Function App setup.
