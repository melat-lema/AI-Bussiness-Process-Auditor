# AI Business Process Auditor

An automated, AI-driven system that analyzes business workflows, Standard Operating Procedures (SOPs), and process logs to identify inefficiencies, compliance risks, and bottlenecks. It replaces expensive, manual consulting with instant, actionable audit reports.

## The Problem
Business process auditing is traditionally slow, expensive, and highly manual. Companies hire external consultants to review workflows, which takes weeks and costs thousands of dollars. Furthermore, internal teams often lack the objective perspective needed to spot hidden bottlenecks, redundant steps, or compliance gaps in their daily operations.

## The Solution
The AI Business Process Auditor automates the entire review cycle. 
- Users input a process description, upload an SOP document, or connect a workflow log.
- The system uses advanced LLMs to analyze the steps against industry best practices (e.g., Lean, Six Sigma).
- It instantly generates a comprehensive Audit Report highlighting risks, inefficiencies, and cost-saving recommendations.
- The report is stored securely and delivered directly to stakeholders via Email/Telegram and a centralized dashboard.

##  Demo & Live Links

- ** Video Walkthrough:** https://drive.google.com/file/d/1GB2gpzL_GM8Vix-njGfoJyqsHZCeuVTG/view?usp=drive_link

##  Architecture & Workflow

```text
[User Input]                  [Automation Engine (n8n)]                  [AI & Data Layer]
     │                                  │                                        │
     ├── 1. Submit Process/SOP ────────▶│                                        │
     │                                  ├── 2. Parse & Chunk Data ──────────────▶│
     │                                  │                                        ├── 3. AI Analysis (Groq/Llama 3)
     │                                  │                                        │   - Identify Bottlenecks
     │                                  │                                        │   - Check Compliance
     │                                  │                                        │   - Calculate Efficiency Score
     │                                  │◀───────────────────────────────────────┤
     │                                  ├── 4. Generate Structured Audit Report  │
     │                                  │                                        │
     │                                  ├── 5. Save to Database ────────────────▶│ (google sheet)
     │                                  │                                        │
     │◀─────────────────────────────────┤                                        │
     │   (6. Receive Report & Alerts)   ├── 7. Send Notification ──────────────▶│ (Telegram/Email)
