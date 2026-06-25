# 🤖 Claude AI — Complete Guide & Reference
> Everything you need to know about Claude AI: What, Who, When, Where, Why, features, pricing, banned regions, use cases, and ready-to-use prompts.

![Anthropic](https://img.shields.io/badge/Made%20by-Anthropic-blue?style=flat-square)
![Version](https://img.shields.io/badge/Claude-Sonnet%204.6%20%7C%20Opus%204.8-orange?style=flat-square)
![Updated](https://img.shields.io/badge/Updated-June%202026-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## 📌 Table of Contents

1. [The 5 W's of Claude AI](#-the-5-ws-of-claude-ai)
2. [Models Lineup](#-models-lineup)
3. [Features A–Z](#-features-az)
4. [Pros & Cons](#-pros--cons)
5. [Pricing & Plans](#-pricing--plans)
6. [Banned & Restricted Countries](#-banned--restricted-countries)
7. [Fable 5 & Mythos 5 — The Ban Story](#-fable-5--mythos-5--the-ban-story)
8. [Use Cases](#-use-cases)
9. [How to Prompt Efficiently](#-how-to-prompt-efficiently)
10. [Ready-Made Prompts](#-ready-made-prompts)
    - [Interview Preparation](#interview-preparation)
    - [Cybersecurity Jobs (Daily Brief)](#cybersecurity-jobs--daily-brief)
    - [English Practice](#english-practice)
    - [Coding Practice](#coding-practice)
    - [Aptitude Practice](#aptitude-practice)
11. [Advanced Feature Usage](#-advanced-feature-usage)
12. [Model Selection Guide](#-model-selection-guide)
13. [Daily Cybersecurity Job Workflow](#-daily-cybersecurity-job-workflow)
14. [Resources & Links](#-resources--links)

---

## ❓ The 5 W's of Claude AI

### 🔵 WHAT is Claude?

Claude is a **large language model (LLM) AI assistant** built by Anthropic. It can:
- Read, write, reason, and analyze text
- Understand and describe images
- Write, debug, and review code
- Browse the web in real time
- Control computers (Computer Use feature)
- Work autonomously on files and tasks (Cowork / Claude Code)

Claude is **text-and-image input, text output** — it does not natively generate images, audio, or video.

It is built on **Constitutional AI (CAI)** — a training framework that teaches the model a set of ethical principles, making it more transparent, safe, and aligned with human values than models trained only on human preference ratings.

---

### 👥 WHO made Claude?

**Anthropic** — an AI safety company founded in **2021** by:
- **Dario Amodei** (CEO) — former VP of Research at OpenAI
- **Daniela Amodei** (President) — former VP of Operations at OpenAI
- A team of former OpenAI researchers

Anthropic's mission: *"The responsible development and maintenance of advanced AI for the long-term benefit of humanity."*

The name "Claude" is a nod to **Claude Shannon**, the father of information theory.

**Key investors:** Google, Amazon (AWS), Spark Capital, and others. Anthropic raised a **$30 billion Series G** in February 2026 and hit **$1 billion ARR** in November 2025 — the fastest AI company to reach that milestone.

---

### 📅 WHEN was Claude created?

| Milestone | Date |
|-----------|------|
| Anthropic founded | 2021 |
| Claude 1 (internal) | Early 2023 |
| Claude 2 (public) | July 2023 |
| Claude 3 family (Haiku, Sonnet, Opus) | March 2024 |
| Claude 3.5 Sonnet | June 2024 |
| Artifacts feature | June 2024 |
| Computer Use feature | October 2024 |
| Claude Code (CLI) | February 2025 |
| Web Search added | May 2025 |
| Claude 4 family launched | May 2025 |
| Skills feature | October 2025 |
| Haiku 4.5 | October 2025 |
| Opus 4.5 | November 2025 |
| Memory → all free users | March 2026 |
| Opus 4.6 (1M token context, agent teams) | February 2026 |
| Claude Cowork (GA) | April 2026 |
| Claude Design | April 2026 |
| Opus 4.8 | May 2026 |
| Fable 5 / Mythos 5 (US-restricted) | June 9, 2026 |

---

### 📍 WHERE can you use Claude?

| Platform | Access |
|----------|--------|
| **Web** | [claude.ai](https://claude.ai) — all tiers |
| **iOS App** | App Store — free & paid |
| **Android App** | Google Play — free & paid |
| **macOS Desktop** | Native app |
| **Windows Desktop** | Native app |
| **Chrome Extension** | Claude in Chrome (browsing agent, beta) |
| **Slack** | Native integration (Team/Enterprise) |
| **Google Workspace** | Docs, Gmail integration |
| **Microsoft 365** | Outlook, Excel, Word, PowerPoint |
| **API** | api.anthropic.com — developer access |
| **AWS Bedrock** | All Claude models |
| **Google Vertex AI** | All Claude models |
| **Microsoft Azure AI Foundry** | Select models (EU inference coming 2026) |

---

### 🎯 WHY use Claude?

- ✅ **Best writing quality** among AI models — less robotic, more natural prose
- ✅ **Best-in-class coding** — #1 on SWE-bench (77%+ score), preferred by 78% of developers
- ✅ **Largest context window** in its class — 200K to 1M tokens (entire codebases, legal documents)
- ✅ **Safety-first** — Constitutional AI reduces hallucination and harmful outputs
- ✅ **Honest about uncertainty** — Claude says "I don't know" rather than confabulating
- ✅ **Persistent memory & projects** — genuine long-term assistant capability
- ✅ **Enterprise trusted** — Deloitte (470,000 employees), Novo Nordisk, Microsoft, Google all use it

---

## 🧠 Models Lineup (June 2026)

| Model | Best For | Context | API Price (Input/Output per MTok) | Available To |
|-------|----------|---------|-----------------------------------|-------------|
| **Haiku 4.5** | Fast, cheap tasks — file reads, Q&A, quick edits | 200K | $1 / $5 | All plans |
| **Sonnet 4.6** | Everyday workhorse — writing, coding, analysis | 1M | $3 / $15 | All plans (default) |
| **Opus 4.8** | Deep reasoning, research, complex code, agentic browser | 200K | $5 / $25 | Paid plans |
| **Fable 5** | Long-horizon autonomous work, 1000 parallel agents | 1M | $10 / $50 | US persons only |
| **Mythos 5** | Fable 5 without cyber safeguards | 1M | Not public | Project Glasswing partners only |

> 💡 **Claude 5 ("Fennec")** is expected mid-2026 — near-Opus performance at Sonnet prices, 50% lower than current flagships.

---

## ⚙️ Features A–Z

### 🗨️ Core Features

#### 1. Chat & Conversations
Natural multi-turn dialogue. Claude remembers everything within a session (up to 200K–1M tokens). Supports text + image input. Works on all platforms.

#### 2. Web Search *(All tiers, since May 2025)*
Toggle ON to fetch real-time information. Claude integrates results with inline citations. API: $10/1000 searches. When OFF, responses draw from training data (cutoff: ~August 2025).

#### 3. Projects *(Paid plans)*
Persistent workspaces where you:
- Upload reference files (PDFs, docs, code)
- Set a custom system prompt for every conversation
- Store knowledge that persists across sessions

**Best practice:** Create separate projects for Job Hunt, Interview Prep, Learning, and Work.

#### 4. Memory *(All plans since March 2026)*
Claude remembers your name, preferences, writing style, and work context across conversations. Two modes:
- **Chat memory** — what Claude picks up from conversations
- **Project memory** — files and instructions in Projects

Can be viewed, edited, or deleted at any time in Settings.

#### 5. Artifacts *(All plans)*
Claude generates interactive content in a side panel:
- Code (runnable)
- Documents (editable)
- Charts and data visualizations
- UI components and mockups

Launched June 2024.

#### 6. File Analysis
Upload and analyze:
- PDFs, Word docs, Excel sheets
- Images (JPG, PNG, etc.)
- Code files
- CSVs and data files

200K tokens ≈ 150,000 words ≈ entire novel or large codebase.

#### 7. Claude Design *(Pro, Max, Team, Enterprise — April 2026)*
Generate interactive prototypes, pitch decks, and UI mockups from text prompts. Figma's stock dropped 7% on launch day — a signal of how seriously the market took this feature.

---

### 🤖 Agentic Features

#### 8. Claude Code *(Pro and above)*
A command-line tool for agentic coding:
- Writes, tests, and refactors code across multiple files
- Runs terminal commands
- Executes multi-step engineering tasks with minimal supervision
- Coordinates hundreds of parallel sub-agents (Opus 4.8+)

Developers describe it as *"more surgical when choosing which files to touch"* than alternatives. Revenue grew 5.5× in 2025.

#### 9. Computer Use *(Beta)*
Claude can control a computer:
- Move cursor, click, type
- Interpret screen content
- Navigate UIs autonomously

Score: 61.4% on OSWorld benchmark. First major AI to directly control a computer interface.

#### 10. Claude Cowork *(Pro and above, GA April 2026)*
Desktop agent for non-developers:
- Grants Claude access to a specified local folder
- Reads, edits, and creates files autonomously
- Supports multi-step task execution
- macOS and Windows

> ⚠️ Back up your files before use — Claude can make modifications without asking for confirmation per step.

#### 11. Skills / MCP *(All paid plans)*
Model Context Protocol — connect Claude to external tools and data:
- Gmail, Google Calendar
- Slack, Asana, Jira, Notion
- GitHub, Salesforce
- Custom databases and APIs

Pre-built Skills for Excel, Word, PowerPoint, PDF. Skills are composable — Claude coordinates multiple automatically.

#### 12. Claude in Chrome *(Beta)*
Browser extension that lets Claude act as a browsing agent:
- Fills forms
- Reads web pages
- Takes actions on your behalf

Score: 84% on Online-Mind2Web.

---

### 🧩 Reasoning Features

#### 13. Extended Thinking
Claude works through a reasoning scratchpad before answering. Dramatically improves performance on:
- Complex mathematics
- Multi-step logic
- Hard coding problems
- Strategic analysis

Available on Sonnet 4.6 (Pro) and Opus (all paid). **Always enable for difficult tasks.**

#### 14. Deep Research / Research Mode *(Pro and above)*
Multi-step research agent:
1. Runs multiple web searches
2. Reads and cross-references sources
3. Synthesizes a structured report with citations

Takes 2–5 minutes. Output is report-grade. Best for competitive analysis, market research, literature reviews.

#### 15. Infinite Chats / Compaction
Addresses context window limits — Claude compresses earlier conversation history to keep working on very long tasks without errors. Introduced with Opus 4.6.

#### 16. Agent Teams / Parallel Sub-agents
Claude can spawn and coordinate multiple specialized sub-agents simultaneously:
- One for core logic
- One for unit testing
- One for documentation

Up to 1000 parallel sub-agents on Fable 5. Standard agent teams on Opus 4.6+.

---

## ✅ Pros & Cons

### ✅ Pros (Strengths)

| Strength | Detail |
|----------|--------|
| **Writing quality** | Most natural, least robotic prose among AI assistants |
| **Context window** | 200K–1M tokens — process entire codebases or book-length documents |
| **Coding ability** | #1 on SWE-bench, preferred by 78% of developers |
| **Honesty** | Acknowledges uncertainty; much less hallucination than GPT |
| **Safety** | Constitutional AI — transparent ethical framework baked into training |
| **Long memory** | Projects + Memory = genuine persistent assistant |
| **Enterprise ready** | SOC2, HIPAA (Enterprise), EU data residency, SAML SSO |
| **Reasoning** | Extended Thinking mode for complex problems |
| **Integrations** | Microsoft 365, Google Workspace, Slack, AWS, GCP, Azure |
| **Agentic** | Claude Code + Cowork = autonomous work on real tasks |

### ❌ Cons (Weaknesses)

| Weakness | Detail |
|----------|--------|
| **Usage limits** | Pro limits can be hit fast on complex conversations |
| **No image generation** | Unlike ChatGPT (DALL-E), Claude cannot create images |
| **No audio/video** | Text and image input only — no voice transcription or video analysis |
| **Over-refusal** | Opus 4.7 had documented false-positive refusal spikes (April 2026) |
| **Consumer market share** | Smaller than ChatGPT in general public use |
| **Outages** | Q1–Q2 2026 infrastructure outages affected power users |
| **Fable 5 export ban** | Most capable model restricted to US persons only (June 2026) |
| **No standalone discount** | No student, educator, or nonprofit pricing tiers |

---

## 💰 Pricing & Plans (June 2026)

### Individual Plans

| Plan | Price | Usage | Best For |
|------|-------|-------|----------|
| **Free** | $0/month | ~30–100 messages/day | Casual use, trying Claude |
| **Pro** | $20/month ($17 annual) | 5× Free | Professionals, daily use |
| **Max 5×** | $100/month | 25× Free | Heavy daily users |
| **Max 20×** | $200/month | 100× Free | Power users, developers |

### Team & Enterprise Plans

| Plan | Price | Min Seats | Best For |
|------|-------|-----------|----------|
| **Team Standard** | $25/seat/month ($20 annual) | 5 | Small–mid organizations |
| **Team Premium** | $125/seat/month ($100 annual) | 5 | Heavy team usage |
| **Enterprise** | Custom (contact sales) | 5+ (150+) | Large orgs, compliance needs |

### What Each Plan Includes

**Free:**
- Sonnet 4.6 (default model)
- Web search (toggleable)
- Memory
- Artifacts
- File uploads
- ❌ No Claude Code
- ❌ No Cowork
- ❌ No Research mode

**Pro ($20/month):**
- Everything in Free, plus:
- Claude Code (CLI)
- Cowork (desktop agent)
- Research mode
- Limited Opus access
- Microsoft 365 (Excel, Outlook, Word)
- Unlimited Projects
- Voice mode

**Max ($100–$200/month):**
- Everything in Pro, plus:
- 5× or 20× more usage
- Priority routing (no slow-downs during peak hours)
- Early feature and model access
- Higher output limits

**Team Standard ($25/seat):**
- Everything in Pro
- SAML SSO
- Central billing & admin controls
- Shared Projects
- No model training on team conversations (by default)
- Slack + Microsoft 365 integrations

**Enterprise (Custom):**
- Everything in Team
- HIPAA compliance
- SCIM provisioning
- Audit logs
- Custom usage guarantees
- Dedicated support
- Custom MSA and invoicing

### API Pricing (Pay-as-you-go)

| Model | Input (per MTok) | Output (per MTok) |
|-------|-----------------|-------------------|
| Haiku 4.5 | $1 | $5 |
| Sonnet 4.6 | $3 | $15 |
| Opus 4.8 | $5 | $25 |
| Fable 5 | $10 | $50 |

**Discounts:**
- **Batch API:** 50% off all models for non-urgent workloads
- **Prompt caching:** 90% off cached reads (store static context like system prompts)
- **Annual billing:** ~17% off Pro and Team Standard

---

## 🌍 Banned & Restricted Countries

Claude operates in **195+ countries**. The following are officially blocked or severely restricted:

### Sanctioned / Blocked Countries

| Country / Region | Reason |
|-----------------|--------|
| 🇷🇺 Russia | US sanctions (OFAC) |
| 🇧🇾 Belarus | US sanctions |
| 🇮🇷 Iran | US sanctions (OFAC) |
| 🇰🇵 North Korea | US sanctions |
| 🇸🇾 Syria | US sanctions |
| 🇨🇺 Cuba | US sanctions |
| 🇺🇦 Crimea / Donetsk / Luhansk | Occupied territory sanctions |
| 🇨🇳 China (mainland) | Not officially supported; access carries compliance risk |

### September 2025 Corporate Policy
Any company more than **50% owned** by entities in China, Russia, Iran, or North Korea is **banned** from using Claude — regardless of where the company is registered. Applies to both API and Web access.

### VPN Warning
> ⚠️ Anthropic actively detects VPN and proxy traffic. Accessing Claude from a restricted region via VPN violates Terms of Service. Payments are non-refundable for ToS violations.

### Common Account Ban Reasons
1. Accessing from a restricted/unsupported region
2. VPN/proxy usage with datacenter IPs
3. Payment failures or chargebacks
4. Repeated ToS violations
5. Suspicious automation patterns

### Account Restriction Types
| Type | Description | Recovery? |
|------|-------------|-----------|
| Temporary suspension | "Account temporarily suspended" | Yes — appeal via support.claude.com |
| Geo-restriction | IP detected in blocked region | Yes — proof of residence required |
| Permanent ban | Repeated violations, chargebacks | Rarely (<15% success on appeal) |
| Rate limit lock | Usage policy downgrade | Usually self-resolves |

---

## 🚫 Fable 5 & Mythos 5 — The Ban Story

### What happened?

On **June 13, 2026**, the US Department of Commerce issued an **emergency export control directive** banning Claude Fable 5 and Mythos 5 from use by all foreign nationals — both inside and outside the United States.

This is the **first time in US history** that export controls have been applied to a publicly released commercial AI model.

### Timeline

| Date | Event |
|------|-------|
| Feb 2026 | Pentagon demands Anthropic allow Claude for mass domestic surveillance & fully autonomous weapons |
| Feb 2026 | Anthropic refuses — cites AI reliability concerns and civil rights principles |
| Mar 2026 | DoD designates Anthropic a "supply chain risk" — first time applied to a US domestic company |
| Mar 26, 2026 | Federal judge issues temporary injunction against DoD's designation |
| Jun 9, 2026 | Anthropic publicly releases Fable 5 — immediately recognized as a massive capability leap |
| Jun 9–12 | Security researchers document Fable 5 autonomously finding and exploiting zero-day vulnerabilities |
| Jun 13, 2026 | US Commerce Department issues emergency export control directive |
| ~90 minutes later | Anthropic shuts down Fable 5 **globally** (cannot verify nationality in real time) |
| Jun 14, 2026 | Major coverage: Fox Business, Fortune, Forbes, Politico, The Economist |

### Why was it banned?

Fable 5 crossed a **capability threshold** in:
- Autonomous cybersecurity (penetration testing, exploit generation)
- Long-horizon autonomous coding
- 1000 parallel sub-agent coordination

The US government concluded that models above a certain performance benchmark in these areas require export controls — similar to the logic used when restricting high-end GPU exports.

### Who is affected?

- ❌ All **non-US citizens** and non-US permanent residents — regardless of physical location
- ❌ A European developer working in San Francisco is **affected**
- ✅ A US citizen working in London is **not affected**

### What about Mythos 5?

Mythos 5 is the same model as Fable 5, but **without cyber safeguards**. It was never released publicly — kept restricted to **Project Glasswing** partners (a small group of trusted organizations working with Anthropic on frontier AI safety research).

### What can international users use instead?

| Alternative | Notes |
|-------------|-------|
| **Opus 4.8** | Excellent for most tasks, fully available internationally |
| **Sonnet 4.6** | Default model, 1M token context, strong coding |
| **Claude 3.5 Sonnet/Opus** | Older but globally available |
| **GPT-5.5** | OpenAI's latest — not currently subject to same restrictions |
| **Open-source (Llama 4, Mistral, DeepSeek)** | Not subject to export controls in most jurisdictions |

---

## 🛠️ Use Cases

### 1. 🗣️ English Language Practice
- Grammar correction with detailed explanations
- Vocabulary building at your CEFR level (A1–C2)
- Conversation practice on any topic
- Email and business writing coaching
- Idiom and phrasal verb explanations
- Pronunciation tips and sentence restructuring

**How to use:** Ask Claude to set a difficulty level, correct you inline, and introduce new vocabulary every few exchanges.

---

### 2. 🧮 Aptitude & Placement Preparation
- Quantitative aptitude (percentages, profit/loss, time-work, speed-distance)
- Logical reasoning (puzzles, series, arrangements)
- Verbal ability (reading comprehension, vocabulary, grammar)
- Data interpretation
- Mock tests with step-by-step solutions

**How to use:** Ask for timed practice sets, then request solution breakdowns with shortcuts and tricks.

---

### 3. 💻 Coding Practice
- DSA problems (arrays, trees, graphs, DP, sorting)
- LeetCode-style challenges at Easy / Medium / Hard
- Code review and optimization suggestions
- Debugging assistance
- System design concepts
- Language learning (Python, Java, C++, JavaScript, Go, Rust)

**How to use:** Use Claude Code (Pro+) to run and test your solutions directly. Ask Claude to role-play as an interviewer.

---

### 4. 🎤 Interview Preparation
- Mock technical interviews (DSA + system design)
- HR and behavioural interview simulation (STAR method)
- Company-specific preparation (Google, Amazon, Infosys, TCS, etc.)
- Resume review and improvement
- Answer scoring and detailed feedback
- Salary negotiation practice

---

### 5. 🔐 Cybersecurity Learning & Career
- Learn OWASP Top 10, MITRE ATT&CK framework
- Understand CVEs and attack vectors
- Study for CEH, OSCP, CompTIA Security+, CISSP
- Code vulnerability review
- Networking fundamentals (TCP/IP, DNS, firewalls)
- SOC analyst workflows and threat hunting concepts
- Daily job market briefs (with web search enabled)

---

### 6. 📝 Content & Professional Writing
- Blog posts, articles, LinkedIn posts
- Technical documentation and SOPs
- Resumes and cover letters
- Business proposals and reports
- Email drafting and rewriting
- Academic essays and research summaries

---

### 7. 📊 Data Analysis
- Upload CSV/Excel and ask for summaries, trends, insights
- Generate Python, R, or SQL analysis code
- Create charts and visualizations (via Artifacts)
- Explain statistical concepts
- Build dashboards from data descriptions

---

### 8. 📚 Research & Learning
- Summarize research papers
- Explain complex academic topics in plain English
- Generate study plans and flashcards from uploaded syllabi
- Create mind maps and revision notes
- Literature reviews with web search + Research mode

---

### 9. 🏢 Business & Strategy
- Business plan creation
- SWOT and competitive analysis
- Investor pitch decks
- Financial model explanations
- Market research reports
- Product roadmap planning

---

### 10. 🎓 Exam Preparation
- GATE, GRE, GMAT, CAT, UPSC, JEE
- Topic-wise practice sets
- Previous year question analysis
- Concept explanations from scratch
- Study schedules and revision plans

---

## 💡 How to Prompt Efficiently

### The 5-Part Prompt Formula

```
[ROLE] + [CONTEXT] + [TASK] + [FORMAT] + [CONSTRAINTS]
```

**Example — Bad prompt:**
```
Give me interview questions for cybersecurity.
```

**Example — Good prompt:**
```
You are a senior cybersecurity hiring manager at Infosys iCyber.
I have 8 months of experience using Splunk and basic knowledge of 
network protocols. I have a technical interview next Tuesday for 
a SOC Analyst role.

Give me the 15 most likely technical questions, ranked by probability, 
with ideal answers of 3–4 sentences each. Format as a numbered list 
with: Question | Why it's asked | Ideal answer.
Flag the 5 I absolutely cannot afford to get wrong.
```

---

### Power Techniques

#### 1. Persona Stacking
Give Claude two or more expert perspectives simultaneously.
```
You are both a cybersecurity recruiter at a top MNC AND a senior 
penetration tester. From the recruiter's side, tell me what makes 
a resume stand out. From the tester's side, tell me what technical 
gaps freshers always have.
```

#### 2. Constraint Forcing
Force concise, actionable responses.
```
Answer in exactly 5 bullet points. Each must be one actionable 
thing I can do today. No fluff, no preamble.
```

#### 3. Example Injection
Upgrade your existing work.
```
Here is an answer I gave in a mock interview: [paste answer].
Rate it 1-10. Rewrite it to be stronger. Explain each change 
and why it improves the answer.
```

#### 4. Simulate Failure
Reverse-engineer success from failure patterns.
```
What are the top 5 reasons candidates fail the technical interview 
for a SOC Analyst role? For each failure, give me one concrete 
way to avoid it.
```

#### 5. Difficulty Ladder
Progress systematically.
```
Start with one easy question. After I answer correctly twice in a 
row, increase to medium. After two correct mediums, go to hard. 
Track my score as we go.
```

#### 6. Extended Thinking (for hard problems)
Say: *"Think step by step before answering"* or toggle Extended Thinking ON.
Best for: math, logic, complex code, multi-variable decisions.

#### 7. Negative Instructions
```
Do NOT give me generic advice.
Do NOT use bullet points.
Do NOT start with "Great question!"
Do NOT explain what you're about to do — just do it.
```

#### 8. Projects + System Prompts
Set a system prompt in your Project:
```
My name is [Name]. I am preparing for cybersecurity roles in India. 
My experience: 8 months, Python and Splunk basics. My target: SOC 
Analyst at a product-based company. Always give practical, specific 
advice. Skip theory unless I ask. Keep answers under 300 words unless 
I ask for detail.
```
Every conversation in that project inherits this context automatically.

---

## 📋 Ready-Made Prompts

### Interview Preparation

#### Mock Technical Interview
```
You are a senior engineer at [Company Name e.g. Google / TCS / Wipro].
Conduct a 30-minute technical interview for the role of [Job Title].
I have [X years] of experience in [Python/Java/C++/etc.].

Rules:
- Ask one question at a time
- Wait for my answer before asking the next
- After each answer, give me:
  → Score (1–10)
  → What I did well
  → What I missed
  → The ideal answer

Structure: 1 warm-up → 3 DSA questions → 1 system design → 2 HR

Begin now.
```

#### HR / Behavioural Interview (STAR Method)
```
Act as an experienced HR interviewer at a top MNC. Ask me 5 
behavioural interview questions for a [Software Engineer / Data 
Analyst / SOC Analyst] role, one at a time.

After each answer:
1. Check if I used STAR format (Situation, Task, Action, Result)
2. Rate it 1–10
3. Tell me exactly what to improve
4. Show me a stronger version of my answer

Start with "Tell me about yourself" and wait for my response.
```

#### Company-Specific Preparation
```
I have an interview at [Company Name] for [Role] in [X days].

Based on their hiring process:
1. List the interview rounds typically used
2. Top 10 topics I must prepare
3. 5 commonly asked questions at this company
4. Tips specific to their interview culture
5. Build me a [X]-day study plan

My current skills: [list skills]
My weak areas: [list weak areas]
```

#### Resume Review
```
Review my resume for a [Role] position at [type of company].

Analyze:
1. ATS compatibility — will it pass automated screening?
2. Clarity and impact of bullet points (use STAR or CAR format)
3. Skills section relevance for this role
4. What's missing that top candidates include
5. Overall impression in 6 seconds (recruiter skim test)

Rewrite my top 3 weakest bullet points to be stronger.

[Paste resume here]
```

---

### Cybersecurity Jobs — Daily Brief

#### Daily Job Market Search
```
[Enable Web Search before using this prompt]

Search the web and give me a cybersecurity job market brief for today.

Include:
1. Top 5 companies currently hiring for cybersecurity roles in India
2. For each company:
   - Role titles available
   - Experience required
   - Key skills needed
   - Approximate salary range
3. Most in-demand certifications this week 
   (CEH, OSCP, CISSP, CompTIA Security+, etc.)
4. Emerging specializations gaining traction 
   (Cloud Security, AppSec, SOC, GRC, Threat Intel)
5. 3 job board links I can check right now

Format as a structured daily digest with headers.
```

#### Skill Gap Analysis for Cybersecurity
```
I want to become a [SOC Analyst / Penetration Tester / Cloud Security 
Engineer / AppSec Engineer / GRC Analyst].

My current skills: [list what you know — networking, tools, languages]
My certifications: [list any certs or "none yet"]

Do this:
1. Map the complete skill set required for this role
2. Identify my specific gaps
3. Rank gaps by priority (what to learn first for hire-ability)
4. Suggest free + paid resources for each gap
5. Give me a realistic month-by-month timeline to be job-ready
6. Tell me what experience level companies typically want 
   and what they pay in India (freshers vs 1-3 yr vs 3-5 yr)
```

#### Cybersecurity Technical Interview Simulator
```
Act as a cybersecurity hiring manager at [Company Name / "a top IT MNC"].
Interview me for [SOC Analyst / Security Engineer / Pen Tester] role.

Ask 10 technical questions covering:
- Networking fundamentals (TCP/IP, OSI, DNS, firewalls)
- Threat detection & incident response
- Common attacks (OWASP Top 10, MITRE ATT&CK)
- Tools knowledge (Wireshark, Nmap, Splunk, Burp Suite)
- One scenario-based question

Ask one at a time. Wait for my answer. Then give:
- What I got right
- What I missed
- The ideal answer

Begin.
```

#### Companies & Experience — Cybersecurity (India)

| Company Type | Examples | Roles | Exp Required |
|-------------|---------|-------|-------------|
| Large IT services | TCS, Infosys, Wipro, HCL | SOC L1/L2, GRC | 0–2 years |
| Consulting firms | Deloitte, EY, PwC, KPMG | GRC, Pen Testing | 1–3 years |
| Product companies | Razorpay, PhonePe, Zepto, Swiggy | AppSec, Cloud Security | 2–4 years |
| Cybersecurity firms | Sequretek, Lucideus, TAC Security | Multiple | 0–3 years |
| Global MNCs | IBM, Palo Alto, Cisco, CrowdStrike | Mid-senior roles | 3–7 years |

---

### English Practice

#### Daily Conversation Practice
```
You are my English conversation partner.

My current level: [Beginner / Intermediate / Advanced] (CEFR: [A2/B1/B2/C1])
Today's topic: [Job interviews / Emails / News discussion / Casual chat]

Rules:
- Use vocabulary at or just above my level
- After every 3 exchanges, highlight 2 mistakes and correct them naturally
- Introduce 1 new idiom or phrase per session with an example sentence
- Gently correct grammar errors inline as we talk
- Don't break flow — keep it conversational

Start the conversation now.
```

#### Writing & Email Correction
```
Please correct the text I wrote below.

For each correction:
1. Show the original sentence
2. Show the corrected version
3. Explain WHY it was wrong (grammar rule, word choice, tone)
4. Give an alternative way to say the same thing

At the end, rate overall: Clarity | Professionalism | Grammar (each 1–10)

[Paste your text here]
```

#### Vocabulary Builder
```
I want to improve my vocabulary for [professional emails / academic 
writing / spoken English / job interviews].

Each day, give me:
1. 5 new words/phrases at [B2/C1] level
2. Definition in simple English
3. Example sentence in a professional/realistic context
4. A common mistake people make with this word
5. A short quiz — use each word in a sentence and I'll fill the blank

Start today's session.
```

---

### Coding Practice

#### DSA Interview Simulation
```
You are my DSA interview coach preparing me for 
[FAANG / product-based / service-based] company interviews.

Target role: [SDE-1 / SDE-2]
Language: [Python / Java / C++]
Today's topic: [Arrays / Linked Lists / Trees / Graphs / DP / Strings]

Give me 3 problems: 1 easy, 1 medium, 1 hard.

For each problem:
- Problem statement (LeetCode-style)
- Constraints
- Expected time & space complexity
- A small hint (no full solution yet)

After I attempt each problem, review my solution for:
- Correctness
- Time & space complexity
- Edge cases missed
- Code quality

Then show the optimal solution with explanation.
```

#### Code Review & Learning
```
Review the code I wrote below.

Analyze for:
1. Correctness — does it solve the problem?
2. Time complexity (Big-O notation)
3. Space complexity
4. Edge cases I may have missed
5. Code quality (naming, readability, structure, DRY principles)
6. How would you improve it?

Then:
- Rewrite an optimized version
- Explain every change you made and why

Problem: [Describe what the code should do]
My code:
[Paste code here]
```

#### System Design Practice
```
You are a senior system design interviewer.

I want to practice designing [URL Shortener / Twitter / Netflix / 
Uber / WhatsApp / Google Drive].

Guide me through:
1. Ask me clarifying questions first (like a real interview)
2. Wait for my answers before proceeding
3. After I sketch the design, critique:
   - Scalability
   - Availability & fault tolerance
   - Database choices
   - API design
   - What I missed
4. Show me the ideal high-level design

Start with your clarifying questions.
```

---

### Aptitude Practice

#### Practice Test Generator
```
You are my placement aptitude trainer.

Topic: [Percentages / Time & Work / Probability / Number Series / 
        Logical Reasoning / Data Interpretation / etc.]

Difficulty: [Easy / Medium / Hard]
Target exam: [Campus placements / CAT / GRE / GMAT / GATE]

Generate 10 questions. Format:
- Question text
- 4 options (A, B, C, D)

I will answer all 10 first. Then:
- Mark each right/wrong
- For wrong answers: step-by-step solution with shortcut tricks
- Final score
- Tell me which concepts to revise
```

#### Weak Area Deep Dive
```
I am preparing for [CAT / GATE / GRE / campus placements].
My weak areas: [e.g. Time-Speed-Distance, Data Interpretation, 
Probability]

For each weak area:
1. Explain the concept from scratch (assume I know nothing)
2. Give me the core formula(s) with memory trick
3. 3 solved examples with step-by-step working
4. Common traps and shortcuts
5. 5 practice questions (with answers at the end)
6. Tell me how frequently this appears in [exam name]
```

---

## 🔬 Advanced Feature Usage

### Setting Up Projects for Maximum Efficiency

**Step 1:** Create a Project with a clear name (e.g. "Cybersecurity Job Hunt 2026")

**Step 2:** Write a system prompt:
```
My name is [Name]. I am a [current role/student] based in [city], India.
Goal: Land a [target role] at a product-based company by [month/year].
Experience: [X months/years] in [skills].
Certifications: [list or "none yet"].
Preferred study time: [X hours/day].
Always give practical, specific advice. Skip theory unless I ask.
Track my progress across our conversations.
```

**Step 3:** Upload key files:
- Your resume (PDF)
- Target job descriptions (copy-paste or PDF)
- Your syllabus or learning plan
- Company research notes

**Step 4:** Every conversation in this project now has full context without re-explaining.

---

### Using Extended Thinking for Hard Problems

Add to any prompt:
```
Think step by step. Show your reasoning before giving the final answer.
```

Or enable Extended Thinking mode (toggle in conversation settings on paid plans).

**When to use it:**
- ✅ Complex math problems
- ✅ Multi-step code architecture
- ✅ Strategy and decision analysis
- ✅ Competitive exam problems
- ✅ Debugging hard issues

**When to skip it:**
- ❌ Simple factual questions
- ❌ Quick rewrites or edits
- ❌ Casual conversation

---

### Research Mode — Best Practices

Enable web search + Research mode, then use:
```
Research [topic] and give me a comprehensive report covering:
1. [Specific angle 1]
2. [Specific angle 2]
3. [Specific angle 3]
Cite your sources. Summarize conflicting information where it exists.
Target length: [X paragraphs / X pages].
```

Takes 2–5 minutes — ideal for competitive analysis, job market research, academic topics.

---

## 📊 Model Selection Guide

| Task | Recommended Model | Why |
|------|-----------------|-----|
| Casual Q&A, daily chat | Sonnet 4.6 (default) | Fast, capable, free tier |
| Writing, emails, content | Sonnet 4.6 | Excellent quality, cost-effective |
| Complex coding, debugging | Opus 4.8 via Claude Code | Best reasoning for hard code |
| Deep research, analysis | Opus 4.8 + Research mode | Best multi-step reasoning |
| Math & logic problems | Extended Thinking on Opus | Shows reasoning chain |
| File & document analysis | Any paid model in Projects | Context window handles large files |
| Autonomous file tasks | Cowork (Pro+) | Desktop agent, no code needed |
| High-volume automation | Sonnet 4.6 API + Batch API | 50% discount on batch |
| Fast, cheap processing | Haiku 4.5 | Cheapest, quickest |
| Long-horizon agent work | Opus 4.8 (or Fable 5 if US) | Multi-agent coordination |

---

## 🔄 Daily Cybersecurity Job Workflow

### Morning Routine (10–15 min)

**Step 1:** Open your "Cyber Job Hunt" Project in Claude (web search ON)

**Step 2:** Run this daily:
```
Search for cybersecurity job postings in India posted in the last 
24 hours. Show: Company | Role | Experience required | Key skills | 
Apply link. Focus on: SOC Analyst, Pen Tester, AppSec, Cloud Security.
```

**Step 3:** For interesting listings, paste the JD and run:
```
I found this job. Am I a fit? What are my gaps? 
What should I highlight in my application? 
[Paste job description]
```

### Weekly Routine

- **Monday:** DSA practice session (1 topic deep)
- **Tuesday:** Mock technical interview
- **Wednesday:** Cybersecurity concept study (OWASP / MITRE / networking)
- **Thursday:** HR interview practice (STAR method)
- **Friday:** Resume update + job applications
- **Weekend:** CTF challenges, TryHackMe, HackTheBox practice

---

## 🔗 Resources & Links

| Resource | URL |
|----------|-----|
| Claude (Web App) | https://claude.ai |
| Anthropic Homepage | https://anthropic.com |
| Claude Documentation | https://docs.claude.com |
| Claude Support | https://support.claude.com |
| Anthropic API Docs | https://docs.anthropic.com |
| Claude Pricing | https://claude.com/pricing |
| Prompt Engineering Guide | https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview |
| Project Glasswing | https://www.anthropic.com/glasswing |
| Claude on AWS Bedrock | https://aws.amazon.com/bedrock/claude |
| Claude on Google Vertex | https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-claude |
| Anthropic Newsroom | https://anthropic.com/news |

### Cybersecurity Learning Resources
| Resource | URL |
|----------|-----|
| TryHackMe | https://tryhackme.com |
| HackTheBox | https://hackthebox.com |
| OWASP | https://owasp.org |
| MITRE ATT&CK | https://attack.mitre.org |
| Cybrary | https://cybrary.it |
| SANS Reading Room | https://www.sans.org/reading-room |

---

## 📝 What Claude Won't Do

Claude will decline requests to:
- Write working malware or exploit code for real systems
- Provide detailed synthesis for chemical/biological weapons
- Generate CSAM or content involving minors sexually
- Help surveil individuals without consent
- Assist with attacks on critical infrastructure

> ℹ️ For cybersecurity: Claude will freely discuss attack concepts, CVEs, OWASP, MITRE ATT&CK, and defensive techniques — but won't write ready-to-deploy exploit code targeting real systems. This pushes you toward understanding rather than copy-pasting, which is better for learning anyway.

---

## 🧾 Summary Card

```
┌─────────────────────────────────────────────────────────┐
│              CLAUDE AI — QUICK REFERENCE                │
├──────────────────┬──────────────────────────────────────┤
│ Made by          │ Anthropic (2021)                     │
│ Training method  │ Constitutional AI (CAI)              │
│ Best for         │ Writing, coding, reasoning, research │
│ Default model    │ Claude Sonnet 4.6                    │
│ Max context      │ 1 million tokens (Sonnet 4.6/Fable5) │
│ Free tier        │ Yes — claude.ai, no credit card      │
│ Pro plan         │ $20/month (best value)               │
│ Claude Code      │ Pro+ — agentic CLI coding tool       │
│ Cowork           │ Pro+ — desktop file agent            │
│ Banned countries │ Russia, Iran, DPRK, Syria, Cuba,     │
│                  │ Belarus, Crimea, China (mainland)    │
│ Fable 5          │ US persons only (export control)     │
│ Mythos 5         │ Project Glasswing partners only      │
│ No image gen     │ Claude cannot generate images        │
│ Knowledge cutoff │ ~August 2025 (use web search for now)│
└──────────────────┴──────────────────────────────────────┘
```

---

## 🤝 Contributing

Found something outdated? Claude releases models and features frequently.

1. Fork this repository
2. Update the relevant section with source links
3. Submit a pull request with date of change

---

## 📄 License

This guide is released under the **MIT License** — free to use, share, and adapt with attribution.

---

*Last updated: June 2026 | Compiled from Anthropic documentation, official blog posts, Wikipedia, and verified third-party sources.*

*This is a community reference guide — not an official Anthropic document.*
