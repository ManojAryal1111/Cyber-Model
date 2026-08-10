# Cyber-Model (REDQUEEN)

A local, offline LLM assistant built for hands-on security research, CTF practice, and lab-based red team training.

## Why I built this

Most cloud LLMs are tuned for general consumer use, which makes them a poor fit for technical security work — walking through exploit-dev concepts, AD attack chains, or web vulnerability classes in the kind of depth that lab and CTF work actually requires. I wanted something that runs entirely on my own hardware, doesn't depend on an internet connection or API quota, and is tuned toward security terminology and workflows.

REDQUEEN runs on `dolphin-llama3:8b` via Ollama and fits comfortably on a 6GB RTX 4050. It has a terminal-style interface because that's the environment I actually work in day to day.

## What it's for

- Exploit development practice (buffer overflows, ROP chains, shellcode) in isolated lab VMs
- Web application security methodology (SQLi, XSS, SSTI, deserialization) against intentionally vulnerable lab targets (DVWA, WebGoat, HTB/THM boxes, etc.)
- Active Directory attack chain walkthroughs (Kerberoasting, DCSync, Golden Ticket) in self-hosted AD lab environments
- General technical assistant for CTF competitions and authorized penetration testing engagements

## What this is *not*

This is a personal lab and learning tool, not a production security product. It is not designed or intended to be pointed at systems you don't own or don't have explicit written authorization to test. There's no built-in scope enforcement — that responsibility sits entirely with whoever is running it, same as any other pentesting tool (Metasploit, Burp Suite, etc.).

## Stack

- Python, Flask
- Ollama (`dolphin-llama3:8b`)
- Runs locally, no cloud dependency

## Setup

```bash
git clone https://github.com/ManojAryal1111/Cyber-Model.git
cd Cyber-Model
pip install -r requirements.txt
ollama pull dolphin-llama3:8b
python redqueen_assistant.py
```

## Responsible use

This project is shared for educational and research purposes. Use it only against systems you own or have explicit written authorization to test. The author is not responsible for misuse. If you're new to security testing, tools like this are most useful alongside a structured lab environment (e.g. HTB, TryHackMe, PortSwigger Labs) rather than live targets.
