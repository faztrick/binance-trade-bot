# 🔒 Security Audit Report — binance-trade-bot

**Date:** 2026-02-26  
**Auditor:** Blackbox AI Security Scanner  
**Scope:** Full codebase review (26 Python files, configs, Docker, CI/CD, dependencies)

---

## ✅ VERDICT: NO MALICIOUS / HIJACKED CODE FOUND

After a thorough review of every Python source file, configuration file, Dockerfile,
CI/CD pipeline, and dependency list, **no evidence of copilot-injected malicious code,
supply-chain attacks, backdoors, or data exfiltration was found.**

---

## What Was Checked

| Category | Check | Result |
|---|---|---|
| **Obfuscated code** | `base64`, `codecs`, `marshal`, `compile`, `eval`, `exec`, `chr()`/`ord()` encoding tricks | ✅ Clean — None found |
| **Reverse shells / OS commands** | `subprocess`, `os.system`, `os.popen`, `/bin/sh`, `/bin/bash`, `cmd.exe` | ✅ Clean — None found |
| **Data exfiltration** | `requests.post`, `urllib`, `http.client`, `smtplib`, `ftplib`, `paramiko`, `socket.connect` | ✅ Clean — None found |
| **Suspicious URLs** | `pastebin`, `ngrok`, `pipedream`, `requestbin`, `transfer.sh`, `gist.github`, `githubusercontent` | ✅ Clean — None found |
| **Credential theft** | Code that reads API keys/secrets and sends them externally | ✅ Clean — Keys are only passed to the legitimate Binance client |
| **Hidden threads / daemons** | Unexpected background threads doing covert work | ✅ Clean — Only 2 legitimate threads (websocket processor + notification worker) |
| **Dependency typosquatting** | Misspelled or suspicious package names in `requirements.txt` | ✅ Clean — All 14 packages are well-known, legitimate libraries |
| **CI/CD pipeline tampering** | Malicious steps, unknown actions, secret exfiltration in GitHub Actions | ✅ Clean — Standard lint + Docker build pipeline |
| **Dockerfile tampering** | Suspicious `RUN` commands, downloading external scripts | ✅ Clean — Standard Python 3.8 multi-stage build |
| **Git history** | Suspicious recent commits with obfuscated changes | ✅ Clean — All commits are routine maintenance/bugfixes |

---

## Detailed Findings

### 1. API Key Handling (LEGITIMATE — No Issue)
- `config.py` reads `API_KEY` and `API_SECRET_KEY` from environment variables or `user.cfg`
- These are **only** passed to `binance.client.Client()` and `BinanceWebSocketApiManager` — the official Binance SDK
- **No code sends these credentials anywhere else**

### 2. `exec_module()` in `strategies/__init__.py` (LEGITIMATE — No Issue)
```python
spec = importlib.util.spec_from_file_location(name, os.path.join(dirpath, filename))
module = importlib.util.module_from_spec(spec)
spec.loader.exec_module(module)
```
This is the **standard Python pattern** for dynamically loading strategy modules from the `strategies/` directory. It only loads files ending in `_strategy.py` from within the project's own directory. **Not malicious.**

### 3. Threading (LEGITIMATE — No Issue)
- `binance_stream_manager.py` — One thread for processing Binance websocket data streams
- `notifications.py` — One daemon thread for async notification delivery via Apprise
- Both are **standard patterns** for this type of application

### 4. Network Connections (LEGITIMATE — No Issue)
- `database.py` connects to `http://api:5123` — This is the **internal Docker service** for the API server (see `docker-compose.yml`)
- `api_server.py` exposes a Flask API on port 5123 — Standard REST API for the frontend
- All external connections go through the official `python-binance` and `unicorn-binance-websocket-api` SDKs

### 5. Dependencies (ALL LEGITIMATE)
| Package | Purpose | Status |
|---|---|---|
| `python-binance==1.0.12` | Official Binance API SDK | ✅ Legitimate |
| `sqlalchemy==1.4.15` | Database ORM | ✅ Legitimate |
| `schedule==1.1.0` | Task scheduling | ✅ Legitimate |
| `apprise==0.9.2` | Push notifications | ✅ Legitimate |
| `Flask==1.1.2` | Web framework | ✅ Legitimate |
| `gunicorn==20.1.0` | WSGI server | ✅ Legitimate |
| `flask-cors==3.0.10` | CORS support | ✅ Legitimate |
| `flask-socketio==5.0.1` | WebSocket support | ✅ Legitimate |
| `eventlet==0.30.2` | Async networking | ✅ Legitimate |
| `python-socketio[client]==5.2.1` | Socket.IO client | ✅ Legitimate |
| `cachetools==4.2.2` | Caching utilities | ✅ Legitimate |
| `sqlitedict==1.7.0` | SQLite-backed dict | ✅ Legitimate |
| `unicorn-binance-websocket-api==1.30.0` | Binance WebSocket API | ✅ Legitimate |
| `unicorn-fy==0.11.0` | Data standardization | ✅ Legitimate |

---

## ⚠️ Non-Malicious Security Recommendations

While no malicious code was found, here are some **general security hardening** suggestions:

1. **CORS is wide open** — `api_server.py` uses `cors_allowed_origins="*"` and `{"origins": "*"}`. Consider restricting to specific origins in production.

2. **No API authentication** — The Flask API endpoints have no authentication. Anyone with network access can query trade history, balances, and coin data.

3. **`filter_period()` bug** — In `api_server.py` line 33, the regex parses `"1d"` (hardcoded) instead of the `period` variable:
   ```python
   num = float(re.search(r"(\d*)[shdwm]", "1d").group(1))  # BUG: should be `period` not `"1d"`
   ```
   This is a **bug, not malicious**, but it means period filtering never works correctly.

4. **Pinned dependency versions** — Good practice already in place. Consider running `pip audit` periodically to check for known CVEs.

5. **`user.cfg` in `.gitignore`** — Good, API keys won't be committed accidentally.

---

## Conclusion

**This codebase is clean.** It is the well-known open-source [binance-trade-bot](https://github.com/edeng23/binance-trade-bot) project. All code follows expected patterns for a cryptocurrency trading bot. There is no evidence of copilot hijacking, supply-chain compromise, or injected malicious code.

The git history shows routine maintenance commits (dependency upgrades, bugfixes, documentation updates) with no suspicious changes.
