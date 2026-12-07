<h1 align="center">Hi, I'm Jammy MacAlton 👋</h1>
<p align="center">
  <b>Automation and AI-agent builder.</b><br/>
  I turn a company's daily back-office grind into bots that run themselves, safely, before anyone gets to work.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell"/>
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium"/>
  <img src="https://img.shields.io/badge/Excel%20COM-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel COM"/>
  <img src="https://img.shields.io/badge/Task%20Scheduler-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Task Scheduler"/>
  <img src="https://img.shields.io/badge/Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white" alt="Obsidian"/>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge" alt="Playwright"/>
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"/>
  <img src="https://img.shields.io/badge/Whisper%20(local%20speech--to--text)-412991?style=for-the-badge" alt="Whisper (local speech-to-text)"/>
  <img src="https://img.shields.io/badge/SQLite%20%2F%20SQLCipher-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite / SQLCipher"/>
  <img src="https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge" alt="Twilio"/>
  <img src="https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white" alt="Cursor"/>
  <img src="https://img.shields.io/badge/Grok-000000?style=for-the-badge&logo=x&logoColor=white" alt="Grok"/>
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude"/>
</p>

---

### 🛠️ What I build

- **A fleet of 20+ browser bots** behind one desktop hub (Command Center): one plugin contract, worker pools, live
  RAM/CPU telemetry, SMS and email reports straight from each bot's output file.
- **The PC2 Cron Chain**, an unattended daily pipeline: refresh a shared workbook from five systems, run collections and
  payment authorizations, post mail-in payments, build dialer lists, and email a verified summary. Dry run by default,
  hard stops, once-a-day locks, watchdog.
- **A multi-agent workflow**: Grok Bot agents watch runs, verify results and review code; Claude and Cursor write and
  maintain bots; they coordinate through a file-based AI Bridge with an approval board, and nothing that moves money happens
  without my OK.
- **An Obsidian knowledge base** that is the design record for every bot: wireframes, failsafe and QoL catalogs,
  templates for the next bot.

### ⭐ Featured project

<table>
  <tr>
    <td>
      <h4>🤖 <a href="https://github.com/JammyMacAlton/back-office-automation">Back-Office Automation Platform</a></h4>
      A production bot fleet and daily cron chain for payments and collections, built with AI agents under written
      safety rules.<br/><br/>
      <img src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/-PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white"/>
      <img src="https://img.shields.io/badge/-Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white"/>
      <img src="https://img.shields.io/badge/-Mermaid-FF3670?style=flat-square&logo=mermaid&logoColor=white"/>
      <br/><br/>
      <b>Inside:</b> Command Center hub · PC2 Cron Chain · Clark Kent policy analysis · contract conversions ·
      safety design · AI Bridge · Obsidian vault
    </td>
  </tr>
</table>

### 🧰 Other tools I've built

Smaller tools that run beside the main platform. They're not in the showcase repo, because they work on private data.

| Tool | What it does | Built with |
|---|---|---|
| **Recap Finder** | Follows a Whisper recap detector I first built in Cursor in Aug 2026. Finds the missing recap on sales calls. It pulls the calls from the dialer, transcribes them **on the PC with Whisper** (nothing goes to a cloud service), finds the recap, cuts it into its own audio file and builds the upload list. A partial recap is not counted as found. | Python, faster-whisper, PyAV, Selenium, pandas, pywebview |
| **Encrypted pipeline database** | Read-only mirror of the daily operations workbook in an encrypted database, with the key held by Windows. It recomputes a payment list in SQL, checks it row by row against Excel, and has a local read-only viewer. | SQLCipher (AES-256), lxml, Windows DPAPI |
| **Daily sales review** | Every morning it reviews the previous day's new sales against a checklist, using the policy-analysis bot, and emails the results. It waits safely around the daily cron chain. | Python, Selenium, pandas, matplotlib, Task Scheduler |
| **Dialer call audit** | Shows who on each dialer list got a call that day. It downloads the dialer's report in its own browser and emails a snapshot picture with KPI tiles plus a small CSV. | Python, Playwright, openpyxl, matplotlib |
| **Dialer agent daily report** | Pulls agents' time detail from the dialer and builds the team productivity report. | Python, Playwright, pandas, openpyxl |
| **Notes scraper** | Nightly pull of every sale's history notes into per-year files and a local database. Only new sales each night. | Python, Selenium, SQLite |

### 🖱️ Building in Cursor

- **In Cursor since Aug 2026**, across about 24 project workspaces: the Command Center hub and its bots, the Obsidian
  knowledge base and the daily report tools.
- **Project rules as standing orders.** 15 always-on Cursor rule files across 9 projects tell the agent how to work in
  each one:
  - edit only the main hub;
  - read the shared knowledge base before changing anything and add a dated entry after;
  - check the AI Bridge inbox;
  - split investigations across parallel subagents;
  - follow a workflow map for the bigger bots.
- **Cursor on the AI Bridge.** Cursor is the third agent beside Grok and Claude. A one-minute task queues its new notes,
  marks them seen and writes its next prompt, so it picks up work without anyone copying and pasting.
- **First Whisper tool.** A recap detector with a FastAPI upload page: download each call, transcribe it with Whisper,
  find the closing recap and clip it out. It was the first version of the idea behind Recap Finder.

### 🧭 How I work

```text
Owner ──approves──▶ AI Bridge board ◀──notes──▶ Grok Bot agents ◀──review──▶ Claude · Cursor
                          │                                │
                          ▼                                ▼
                 Obsidian knowledge base           bots + daily cron chain
```

- Dry run first. Prove a fix the way production runs it. Verify before saying done.
- Every number in a report comes from an output file.
- Agents propose; a person approves anything that moves money.

<!-- Optional: GitHub stats cards. These only count PUBLIC repos unless you self-host the card with a token,
     so they may look sparse until the showcase is public. Delete this block if you prefer a cleaner page. -->
<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=JammyMacAlton&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=JammyMacAlton&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</p>
<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=JammyMacAlton&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>
