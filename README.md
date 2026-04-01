# 🇧🇩 Bangladesh Individual Income Tax Assessment — Claude Skill

> A professional, interactive tax assessment tool for Claude that guides you step-by-step through calculating your Bangladesh individual income tax — with smart forms, live research, and personalised saving tips.

---

## 📋 Table of Contents

- [What Does This Skill Do?](#what-does-this-skill-do)
- [Who Is It For?](#who-is-it-for)
- [How to Install](#how-to-install)
- [How to Use It](#how-to-use-it)
- [What It Covers](#what-it-covers)
- [Tax Law Basis](#tax-law-basis)
- [Known Limitations](#known-limitations)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Contributing / Feedback](#contributing--feedback)

---

## What Does This Skill Do?

This is a **Claude skill** — a plugin that supercharges Claude (the AI assistant) to act as your personal Bangladesh tax consultant. Once installed, you can simply ask Claude things like:

- *"Calculate my income tax for this year"*
- *"How much tax do I owe in Bangladesh?"*
- *"Can you help me reduce my tax bill?"*
- *"What are the tax slabs in Bangladesh?"*

...and Claude will walk you through the entire process interactively, using clean on-screen forms — no need to type numbers in chat.

### The full journey looks like this:

```
1. Select your assessment year
       ↓
2. Claude researches the latest tax rules live from the web
       ↓
3. You get a plain-English tax briefing (rates, exemptions, deadlines)
       ↓
4. Claude collects your income details via guided forms
       ↓
5. You see a full step-by-step tax calculation
       ↓
6. Claude advises on legal ways to reduce your tax
```

---

## Who Is It For?

This skill is designed for **any individual taxpayer in Bangladesh**, including:

| Taxpayer Type | Supported? |
|---|---|
| Salaried employees (single employer) | ✅ |
| Employees who changed jobs mid-year | ✅ |
| Employees with mid-year salary increments | ✅ |
| Business owners & self-employed professionals | ✅ |
| Freelancers earning in foreign currency | ✅ |
| Non-Resident Bangladeshis (NRBs) with remittance income | ✅ |
| Landlords with rental income | ✅ |
| Investors (shares, mutual funds, savings certificates, FDR) | ✅ |
| People with multiple income sources | ✅ |
| First-time filers with no tax knowledge | ✅ |

---

## How to Install

Installing a Claude skill takes less than a minute. Follow these steps:

### Step 1 — Download the skill file

Click the file named **`bd-individual-tax-assessment.skill`** in this repository, then click the **Download** button (or the ⬇️ raw download icon).

### Step 2 — Open Claude

Go to [claude.ai](https://claude.ai) and sign in to your account. You'll need a **Claude Pro** or higher plan to use custom skills.

### Step 3 — Go to Settings

Click your profile picture or initials in the top-right corner, then select **Settings**.

### Step 4 — Find the Skills section

In Settings, look for **"Custom Skills"** or **"Skills"** in the left sidebar. Click it.

### Step 5 — Upload the skill

Click **"Add Skill"** or **"Upload Skill"**, then select the `.skill` file you downloaded in Step 1.

### Step 6 — Done! 🎉

The skill is now installed. Start a new conversation with Claude and say something like **"Help me calculate my Bangladesh income tax"** — Claude will take it from there.

---

## How to Use It

You don't need to learn any commands. Just talk to Claude naturally. Here are some things you can say to get started:

```
"Calculate my income tax for AY 2025-26"
"How much tax do I owe this year in Bangladesh?"
"I want to file my income tax return — can you help?"
"What's the tax-free limit in Bangladesh?"
"I'm a freelancer — how do I handle my taxes in Bangladesh?"
"I changed jobs this year — how does that affect my tax?"
```

Claude will then guide you step-by-step. You'll see interactive forms appear on screen — just fill them in and hit Submit. No need to type your salary figures into the chat.

### What information will you need?

Have the following handy before you start (don't worry — Claude will ask for each one at the right time):

- **Salary details** — basic pay, allowances, bonus (your payslip or salary certificate helps)
- **Other income** — rent received, business profit, interest, dividends, capital gains
- **Investments** — savings certificates, life insurance premiums, DPS, provident fund contributions, shares bought
- **Tax already paid** — TDS deducted by your employer (shown on your salary certificate)
- **Car advance tax paid** (if applicable)

> 💡 **Tip:** You can also upload your salary certificate as a PDF or image — Claude will read it automatically and extract the figures for you.

---

## What It Covers

### ✅ Income Types
- Salary income (basic, HRA, conveyance, medical, bonus, festival allowance)
- Company perquisites (car, housing, utilities provided by employer)
- Business / professional income
- Rental income from property
- Interest income (bank deposits, savings certificates, FDR)
- Dividend income
- Capital gains from shares
- Freelance / foreign-currency income
- NRB remittance income

### ✅ Exemptions & Deductions
- Tax-free threshold (varies by age, gender, disability status)
- 1/3 salary exemption (up to ৳5,00,000 ceiling for AY 2025-26)
- Actual expense reimbursements (official duty expenses)
- NRB remittance exemption (fully exempt from taxable income)

### ✅ Investment Rebate
- Rebate-eligible instruments: life insurance, savings certificates, DPS, provident fund, shares, mutual funds, and more
- Rebate calculated per Income Tax Act 2023 Section 78

### ✅ Tax Calculations
- Progressive slab-by-slab breakdown
- Minimum tax (location-based for AY 2025-26)
- Advance tax (TDS by employer, car advance tax)
- Net tax payable or refund due

### ✅ Optimisation Advice
- Identifies missed savings opportunities
- Recommends legal investment instruments to reduce tax
- Recalculates live if you want to explore "what if" scenarios

---

## Tax Law Basis

This skill is built on:

| Source | Details |
|---|---|
| **Income Tax Act 2023 (ITA 2023)** | Primary statute governing individual income tax in Bangladesh |
| **Finance Ordinance 2025** | Amendments effective from 1 July 2025 (AY 2025-26 onwards) |
| **Income-tax Paripatra 2025-2026** | Official NBR circular — the authoritative source for rates and rules |
| **NBR (National Board of Revenue)** | Live web research from nbr.gov.bd at the start of every session |

The skill also performs **live web research** at the start of every session to pick up any NBR circulars or Finance Ordinance updates issued after the skill was last updated.

### Assessment Years Supported

| Assessment Year | Income Year | Status |
|---|---|---|
| AY 2025–2026 | 1 July 2024 – 30 June 2025 | ✅ Fully supported |
| AY 2026–2027 | 1 July 2025 – 30 June 2026 | ✅ Supported (pre-announced items confirmed; full Finance Ordinance 2026 pending) |

---

## Known Limitations

This skill is actively maintained but has a few items still being verified or refined:

| Item | Status |
|---|---|
| Tax slab band sizes | ✅ Verified against Finance Act 2024 |
| Investment rebate rate (3% of taxable income) | ✅ Confirmed per ITA 2023 Section 78 |
| 6th Schedule Part 3 — full list of rebate-eligible instruments | ⚠️ Under verification |
| Company car perquisite monthly rates | ⚠️ Being updated to match Paripatra 2025-26 |
| AY 2026-27 — Finance Ordinance 2026 (not yet issued) | ⏳ Will be updated once declared |

> ⚠️ **Important:** This skill is an informational tool. It is not a substitute for professional tax advice. For complex situations (large businesses, legal disputes, foreign income structures), please consult a qualified chartered accountant or tax lawyer.

---

## Frequently Asked Questions

**Q: Is my data safe? Does Claude store my salary details?**
A: Claude does not store conversation data between sessions by default. Your figures are only used within the current conversation to calculate your tax. See [Anthropic's privacy policy](https://www.anthropic.com/privacy) for full details.

**Q: Do I need a paid Claude plan?**
A: Custom skills currently require a **Claude Pro** plan or higher on claude.ai.

**Q: What if my income situation is complicated (multiple jobs, overseas income)?**
A: The skill is built to handle complexity — multiple employers, job changes mid-year, foreign income, NRB status, and mixed income sources are all supported. Just tell Claude your situation in plain language.

**Q: The tax amount looks wrong — what should I do?**
A: Please open an issue in this repository describing your situation (without sharing personal details). You can also tell Claude "I think this might be wrong — can you explain the calculation?" and it will walk you through each step.

**Q: Can I use this for my business income tax?**
A: This skill covers **individual income tax only**, including business income earned by individuals (Schedule C type). It does not cover corporate income tax for companies.

**Q: How current is the information?**
A: The skill performs a live web search at the start of every session, so it will pick up any recent NBR announcements. The built-in reference data covers AY 2025-26 and AY 2026-27.

---

## Contributing / Feedback

Found a bug? Have a suggestion? Notice something that doesn't match the latest NBR rules?

- **Open an issue** in this repository with as much detail as possible, including the NBR source (circular number, gazette reference, or Paripatra page) if you have it

---

## Disclaimer

This tool is provided for **informational and educational purposes only**. While every effort has been made to ensure accuracy against the Income Tax Act 2023 and the Income-tax Paripatra 2025-2026, tax law is complex and subject to change. The authors accept no liability for errors or omissions. Always verify your final tax position with the NBR or a qualified tax professional before filing your return.

---

*Built with ❤️ for Bangladeshi taxpayers. Powered by [Claude](https://claude.ai) by Anthropic.*
