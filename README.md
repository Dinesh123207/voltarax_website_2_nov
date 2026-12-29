<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="voltarax_website_2_nov — Project Banner" />
</p>

# Voltarax Web Platform

## Detailed Summary

Full-stack energy and hardware telemetry web platform located in `voltarax-web/`. Unifies a Next.js frontend, Express API backend, Firebase database/emulator, Python AI engine, and NodeMCU / Raspberry Pi hardware modules — complete with a one-command Windows demo launcher (`run-voltarax.py`) using isolated synthetic demo data and extensive engineering documentation in `docs/`.

## Architecture / Flow Diagram

```mermaid
flowchart LR
  HW["Hardware (NodeMCU / Raspberry Pi)"] --> BE["Express API Backend (voltarax-web/backend)"]
  FB["Firebase / Local Emulator"] <--> BE
  BE <--> AI["Python AI Engine (voltarax-web/ai-engine)"]
  FE["Next.js Frontend (voltarax-web/frontend)"] <--> BE
  LAUNCH["run-voltarax.py Launcher"] --> FE
  LAUNCH --> BE
```

## Process Flow

```mermaid
flowchart TD
  A["1. Run python run-voltarax.py --setup (one-time deps)"] --> B["2. Launch Firebase emulator, Express API & Next.js web app"]
  B --> C["3. Log in with synthetic demo admin credentials printed in terminal"]
  C --> D["4. Hardware / fixture telemetry flows through Express API"]
  D --> E["5. AI engine processes energy/carbon/inspection analytics"]
  E --> F["6. Dashboard renders live/demo workflows on localhost:3000"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Next.js, TypeScript / JavaScript, CSS |
| **Backend** | Node.js, Express API |
| **Database / Rules** | Firebase & Firebase Local Emulator (`firebase.rules.json`) |
| **AI Engine** | Python (`voltarax-web/ai-engine/`) |
| **Hardware** | C / C++ (`voltarax-web/hardware/` — NodeMCU / Raspberry Pi) |
| **DevOps** | Docker Compose, GitHub Actions, Renovate, PowerShell / Python launcher |

## Repository Structure

- `voltarax-web/frontend/` — Next.js web UI
- `voltarax-web/backend/` — Express API & auth
- `voltarax-web/ai-engine/` — Python analytics
- `voltarax-web/hardware/` — embedded firmware
- `run-voltarax.py` — local demo launcher
- `docs/` — `START_HERE.md`, `API.md`, `VERIFICATION_AND_RUN_GUIDE.md`, `DEPLOY.md`

## Getting Started

```powershell
python run-voltarax.py --setup
python run-voltarax.py
```
Opens `http://localhost:3000` with temporary synthetic demo data (does not modify live Firebase).
