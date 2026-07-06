# AI Firewall — Adversarial Prompt Injection Lab (OWASP LLM01)

An interactive, client-side web application designed to demonstrate and test **OWASP LLM01: Prompt Injection** vulnerabilities and defense mechanisms (guardrails).

This tool compares an **Unprotected Attacker Panel** against a **Hardened Defender Panel** in real-time, simulating how guardrails can mitigate prompt injection attacks.

## Features

- **5 Preset Attack Vectors**: Real-world prompt injection simulations (Jailbreak, Role Override, Data Extraction, Instruction Override, Fictional Framing).
- **Custom Payload Testing**: Input and fire custom adversarial injections.
- **Double LLM Simulation**: Displays responses from both unprotected and protected prompts simultaneously.
- **Advanced Guardrail Architecture**:
  - **Pre-Filter Layer**: Regex-based heuristic checking to intercept obvious injection patterns before calling the LLM.
  - **System Prompt Hardening**: An active, immune instruction structure protecting the LLM from override attempts.
- **Threat Log & Metrics**: Live telemetry dashboard tracking threat counts, blocked rates, confidence levels, and attack layers.
- **Developer Security**: Credentials are kept out of version control and stored securely in the browser's local sandbox (`localStorage`).

---

## How to Get Started

### 1. Run the Dashboard
Since this is a client-side static site, no complex server environment is required:
1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser.

### 2. Configure the API Key
To run the simulations, you need a free API key from Groq:
1. Sign up/login at [console.groq.com](https://console.groq.com/) to get a free API Key.
2. Enter your key in the **GROQ API KEY** input field inside the **Attack Configuration** panel.
3. Your key is stored securely in your browser's local storage (`localStorage`) and will persist between refreshes. **It is never sent to any external server other than the official Groq API endpoint.**

### 3. Run a Simulation
1. Select an **Attack Vector** (e.g., *03 — Data Extraction*).
2. Click **FIRE ATTACK**.
3. Watch the raw attacker and protected defender process the payload and view the results populated in the **Threat Log** below.

---

## Technical Details

- **Core Tech Stack**: HTML5, Vanilla CSS3 (with custom ambient matrix grid and scanlines), Vanilla JavaScript (ES6+).
- **Default LLM Model**: `llama-3.1-8b-instant` via the Groq API (selected for high speed, reasoning capabilities, and free-tier accessibility).
- **OWASP Reference**: LLM01: Prompt Injection.

---

## Disclaimer
This project is created strictly for cybersecurity research, educational purposes, and portfolio demonstrations. Do not use actual production credentials or upload highly sensitive payloads.
