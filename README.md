# Niva — Local AI Assistant for Desktop

> Run powerful AI models locally — no internet, no external servers, no privacy concerns.

**Platform:** Windows · macOS · Linux  
**Status:** Live  
**Website:** [nivacore.ir](https://nivacore.ir)

---

## Overview

Niva is a desktop application that lets you use local AI models through a clean, Persian-friendly interface. Install Niva, and it handles the rest — no cloud dependency, no data leaving your machine.

Built for privacy-first users, teams, and organizations that need AI capabilities without external exposure.

---

## Key Features

- **Local AI** — Connects to Ollama-powered models running on your machine
- **Persian UI** — Designed with Persian-speaking users in mind
- **Network Mode** — Supports local network IP for team deployments
- **Community & Enterprise Editions** — Flexible licensing for individuals and organizations
- **Offline License Validation** — RSA-based `.niva` license files, verified without internet
- **Simple Installation** — One installer for Windows (PowerShell + bash scripts for macOS/Linux)

---

## Architecture

| Layer | Technology |
|-------|------------|
| UI | Flutter Web |
| Backend | Node.js (bundled via `pkg`) |
| AI Runtime | Ollama API |
| Local Server | `localhost:3500` (static files + proxy) |
| License System | RSA offline signature verification |

The Node.js binary serves Flutter Web static files and acts as a proxy between the UI and the Ollama API — running entirely on-device.

---

## Editions

| Feature | Community | Enterprise |
|---------|-----------|------------|
| Local AI models | ✅ | ✅ |
| Persian UI | ✅ | ✅ |
| Network mode | ❌ | ✅ |
| Priority support | ❌ | ✅ |
| Offline license | ❌ | ✅ |

---

## Note

Source code is closed-source. This repository serves as a product showcase.  
Download and documentation available at [nivacore.ir](https://nivacore.ir).

---

**Built by [Hossein Valipour](https://github.com/hosivay)**
