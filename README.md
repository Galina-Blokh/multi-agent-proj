# Multi-Agent Project

> Note: This repository is a demo accompanying the presentation: https://docs.google.com/presentation/d/12de_SBABlv9wcF4AdW9z9PkxS2JA_MN3N0lKhbSzxdY/edit?usp=sharing

Interactive multi-agent system powered by an orchestrator and several domain agents. Environment variables are loaded from a local `.env` (or `env`) file using `python-dotenv`.

## Prerequisites
- Python 3.10+ recommended
- pip

## Recommended setup (virtual environment)
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\\Scripts\\activate
pip install -U pip
pip install -r requirements.txt
```

## Environment variables
Create a `.env` file in the project root (never commit secrets). Example keys used by AWS:
```env
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_SESSION_TOKEN=...
AWS_DEFAULT_REGION=us-east-1
```
Notes:
- `quickstart.py` calls `load_dotenv()` at startup, so variables from `.env` (or `env`) are loaded automatically.
- `.gitignore` excludes `.env` and `env` to keep credentials out of git.

## Install dependencies
Dependencies are listed in `requirements.txt`:
- agent_squad (core orchestrator and agents)
- boto3 (AWS SDK)
- python-dotenv (loads `.env`)

Install:
```bash
pip install -r requirements.txt
```

## Run
From the project root `multi-agent-proj/` run:
```bash
python quickstart.py
```
Interactively type your prompts. Type `quit` to exit.

## Git usage (optional)
Initialize and make the first commit:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
```
Add your GitHub remote (replace placeholders):
```bash
git remote add origin https://github.com/<YOUR_USERNAME>/<REPO_NAME>.git
git push -u origin main
```

## Troubleshooting
- Large files/venv accidentally committed and push rejected by GitHub:
  - Ensure local virtual environments are ignored (the repo's `.gitignore` includes `py11/`, `.venv/`, `venv/`, `ENV/`).
  - If already tracked, untrack them and recommit:
    ```bash
    git rm -r --cached py11 .venv venv ENV
    echo -e "py11/\n.venv/\nvenv/\nENV/" >> .gitignore
    git add .gitignore
    git commit -m "Stop tracking local virtualenv files"
    git push -u origin main
    ```

## Project structure
- `quickstart.py` — entrypoint to the interactive multi-agent CLI.
- `.env` — local environment variables (ignored from git).

## Presentation
This project is showcased in the following presentation:
https://docs.google.com/presentation/d/12de_SBABlv9wcF4AdW9z9PkxS2JA_MN3N0lKhbSzxdY/edit?usp=sharing

## Security
Never share or commit your real credentials. Rotate any credentials that may have been exposed.
