
This guide covers both **running the system in Foundry** and **local development setup**.
### 1) Requirements
- Foundry VTT **v14** (verified on **14.359**)
- Node.js (recommend current LTS, e.g. 20+)
- npm
- Git
---
### 2) Install the System in Foundry (End User)
1. Open Foundry and go to **Game Systems**.
2. Click **Install System**.
3. Use this manifest URL:  
   `https://github.com/VacantFanatic/sla-foundry/releases/latest/download/system.json`
4. Install, then create a world using **SLA Industries 2nd Edition**.
If installing manually:
1. Download the release zip.
2. Extract to your Foundry data path under `Data/systems/`.
3. Ensure folder name is exactly `sla-industries`.
4. Restart Foundry.
---
### 3) Local Development Setup (Contributor)
1. Clone into your Foundry systems directory:
> ```bash
> git clone https://github.com/VacantFanatic/sla-foundry.git sla-industries

Move into the project:
> ```bash
> cd sla-industries

Install dependencies:
> ```bash
> npm install

4) Build and Watch CSS
The system compiles SCSS into css/sla-industries.css.

One-time build:
> ```bash
> npm run build

Watch mode during development:
> ```bash
> npm run watch

5) Run Tests
Unit tests:
> ```bash
> npm run test:unit

Install Playwright browser (first time):
>```bash
>npm run test:e2e:install

End-to-end tests:
>```bash
>npm run test:e2e

Full test suite:
>```bash
>npm test


6) Validate in Foundry
Launch Foundry.
Open a world using this system.
Confirm system loads without console errors.
Smoke test:
Create a Character actor.
Drag a Species item.
Roll a weapon attack.
Open inventory and use a consumable/drug action.

7) Optional Modules (Recommended, Not Required)
[Tokenizer](https://foundryvtt.com/packages/vtta-tokenizer/)
[Autocomplete Inline Properties](https://foundryvtt.com/packages/autocomplete-inline-properties/)

8) Useful Reference Links
Foundry development docs: https://foundryvtt.wiki/en/development
Foundry knowledge base: https://foundryvtt.com/kb/

Current system manifest: [latest system.json](https://github.com/VacantFanatic/sla-foundry/releases/latest/download/system.json)