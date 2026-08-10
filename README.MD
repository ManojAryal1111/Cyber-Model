# REDQUEEN

A no-bullshit red-team assistant that runs locally.  
I got tired of sanitised LLMs refusing to generate a simple PoC during authorised engagements, so I built this.  
It uses `dolphin-llama3:8b` via Ollama, fits on a 6 GB RTX 4050, and answers like an operator – not a compliance officer.

## What it actually does

- Exploit dev (buffer overflows, ROP, shellcode for x86/x64/ARM)
- Web attacks (SQLi, XSS, SSTI, deserialisation)
- Active Directory (DCSync, Golden Ticket, Kerberoasting)
- Malware PoCs, AV/EDR bypass tricks
- Network protocol fuzzing ideas & payloads
- Full code dumps, step-by-step commands, no vague theory

It operates in three modes you can switch on the fly:
- **Vuln Discovery** – helps you poke at a target and find bugs
- **Exploit Dev** – delivers reliable, working exploit code
- **Security Review** – tears apart your code/config and lists weaknesses

---

## Why another AI security tool?

Because `ChatGPT` / `Claude` will refuse half the things I need during a real test.  
REDQUEEN runs **uncensored**, offline, on your own hardware – it assumes you own the target.  
If you ask for a USB Rubber Ducky payload or a RAT skeleton, it just gives it to you. No ethical lectures.

---

## Quickstart

1. Install Ollama from [ollama.com](https://ollama.com) and start it.
2. Pull the recommended model:  
   `ollama pull dolphin-llama3:8b`
3. Install Python dependencies:  
   `pip install flask requests`
4. Clone this repo, then run:  
   `python redqueen_webui.py`
5. Open `http://localhost:5000` – you'll see a CRT terminal interface.

Optional flags:
```bash
python redqueen_webui.py --port 8080 --model dolphin-mistral:7b