### Hi, I'm Ultim 👋

I build automation that runs unattended in production: bots that read real-world data, decide, and act on-chain or on the web.

**What I work with:** Python · LLM agents (Claude, Groq) · speech-to-text (Whisper) · OCR · web3 / Polygon · Flask · n8n · Linux / cron / systemd on my own VPS

---

#### 🔭 Projects

**UMA Resolution Bots** — a set of bots that resolve Polymarket prediction markets through the UMA Optimistic Oracle.
They pull the official source for each market (NOAA weather stations, podcast audio, earnings-call transcripts), work out the answer, and submit it on Polygon.
Running 24/7 on a 4-core VPS, paper-tested against historical markets before any live run, fail-closed by design: if the data is uncertain, the bot does nothing.

**Stream Clipper** — automatic clipping of Twitch / Kick streams.
Detects highlight moments from chat activity, audio and the game HUD, cuts them into vertical shorts with captions, and queues them for a human to approve.

**[n8n automations](https://github.com/UltimYT4445/n8n-automations)** — workflow collection.

---

#### 🛠 How I work
- Evidence before claims: backtests on real data and logs, not "it compiles"
- Fail-closed over fail-open when money is involved
- Small VPS, many processes: logs, alerts, dashboards behind nginx + auth
