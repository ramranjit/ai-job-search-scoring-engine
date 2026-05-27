# ai-job-search-scoring-engine
AI-powered scoring engine that evaluates job descriptions against a weighted 7-dimension rubric to identify high-fit roles. Built with Claude API and prompt engineering.
# AI Job Search Scoring Engine

A systematic approach to evaluating job descriptions using a weighted 
multi-dimension rubric powered by Claude API and prompt engineering. 
Built to eliminate guesswork from job searching and surface only 
high-fit roles worth pursuing.

## The Problem

Manual job searching is inconsistent and time-consuming. Most people 
read job descriptions and apply based on gut feel, leading to wasted 
applications on poor-fit roles and missed opportunities on strong ones.

## The Solution

A structured scoring engine that evaluates every job description against 
7 weighted dimensions and returns a score out of 100. Roles above 85 
are Priority. Roles 80-84 are Stretch. Below 80 are skipped.

## Scoring Rubric — 7 Dimensions (100 points total)

| Dimension | Points | What earns maximum |
|-----------|--------|--------------------|
| AI Strategy and System Design | 25 | Designing AI systems end-to-end, solution architecture, owning implementation from strategy through deployment |
| Client Implementation | 15 | End-to-end client delivery, stakeholder management, full cycle from requirements through go-live |
| GTM and Revenue Operations | 15 | Explicit GTM ops, revenue systems, marketing-sales alignment |
| Automation Design | 10 | Tool-agnostic workflow design: Make, n8n, Zapier — picking the right tool for the job |
| Salary | 15 | Confirmed above target range scores maximum. Undisclosed scores neutral. Below floor scores zero |
| Company Type | 10 | 10-200 person B2B SaaS or AI-native startup scores highest. Enterprise scores lowest |
| Location | 10 | Remote Canada or home base scores highest. In-office commute scores lower |

## Threshold Bands

- 85 to 100: Priority — apply today
- 80 to 84: Stretch — apply if bandwidth allows
- Below 80: Skip — do not apply

## How It Works

1. Job description is passed to Claude API with a structured prompt
2. Claude evaluates the JD against each dimension and assigns a score
3. Scores are summed and a band is assigned
4. Output includes score, band, reasoning per dimension, and application recommendation

## Sample Output
Company: Series B Fintech SaaS (anonymised)
Role: GTM Automation Specialist
Score: 88 / 100
Band: Priority

Dimension breakdown:
- AI Strategy and System Design: 22/25
- Client Implementation: 9/15
- GTM and Revenue Operations: 14/15
- Automation Design: 10/10
- Salary: 13/15 — confirmed $90,000 to $135,000 CAD range
- Company Type: 10/10 — Series B, 51-200 people
- Location: 10/10 — Fully remote Canada

Recommendation: Apply today. GTM RevOps resume version.

## Companion App

Built a full job search hub as a React application using the Claude 
API with persistent storage. Features include daily job feed with 
scored roles, application tracker with status management, company 
outreach pipeline, and the scoring rubric always visible.

App link: [Job Search Hub](https://claude.ai/public/artifacts/41ddd6a3-4a9e-466e-b428-72e1159b51e1)

## Tools Used

- Claude API for JD analysis and scoring
- Prompt engineering for structured output extraction
- Make for workflow automation
- React for companion application
- Claude persistent storage API for cross-session data retention

## About

Built by Ranjit Ramanujam — GTM and AI Implementation specialist with 
10 years in B2B SaaS. This system has scored 150+ job descriptions and 
processed 40+ applications per week.

LinkedIn: https://linkedin.com/in/ranjit-ram/
