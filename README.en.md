# Continuity Kit (INEMA)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

When a system goes down or an attack hits, the damage depends on what was ready beforehand. The Continuity Kit is a free set of printable sheets and a simple checker, made for small businesses, city halls and independent professionals. It helps you define what cannot stop, who decides, how to protect your data and what to do in the first 24 hours. All you need to start is paper, a pen and half an hour with your team. It is educational material and does not replace technical or legal advice.

## User guide

Full guide: **https://inematds.github.io/continuidade-ciber/guia/en/**

## Quick start

```bash
git clone https://github.com/inematds/continuidade-ciber.git
cd continuidade-ciber
cp verificador/plano-modelo.json meu-plano.json     # fill in with your plan data
python3 verificador/verifica.py verificador/plano-exemplo.json --hoje 2026-11-13   # see the score and what is missing (fictional example)
```

## How much it costs

Nothing: the guide, the sheets, and the checker are free, with no subscription and no usage fees. Your only cost is paper and printing. If you don't yet have an external drive or cloud storage for the backups the kit recommends, that's separate: check the price on the official website.

- **📦 What you use:** The checker is optional and runs on Python 3, which is free. It reads your plan, gives it a score from 0 to 10, and shows what's missing. The sheets only require paper and a pen.

## What’s in the kit

This kit helps you agree, before a crisis hits, on what must keep running, who decides, how to protect data, and what to do in the first 24 hours. Here’s what you get:

**The main pieces**

- **[What must keep running](kit/en/01-o-que-nao-pode-parar.html)**: lists up to 5 essential services, with an owner, how long each can stay down, and what to do on paper.
- **[Who decides](kit/en/02-quem-decide-papeis.html)**: defines who decides, who communicates, who handles the technical side, and who fills in for each person.
- **[Contacts and vendors](kit/en/03-contatos-fora-do-sistema.html)**: gathers, on two sheets, phone numbers kept outside the system and critical vendors, with a plan B for each one.
- **[First 24 hours plan](kit/en/04-plano-primeiras-24h.html)**: shows what to do in three steps: stop the damage, switch to manual mode, and restore calmly.
- **[Protection checklist](kit/en/05-protecao-checklist.html)**: checks four areas: backups, passwords, updates, and who has access to each system.
- **[Manual mode forms](kit/en/07-fichas-modo-manual.html)**: keeps work going on paper, with forms for customer service, receipts, orders, and daily tracking.
- **[Ready-made notices](kit/en/08-aviso-clientes-cidadaos.html)**: provides four message templates for customers and residents, from the first notice to the return to normal.
- **[Plan checker](verificador/verifica.py)**: reads the plan you filled out on your computer, gives a score from 0 to 10 across 15 points, and flags what is missing.

**What else is included**

- **[Incident log](kit/en/09-registro-do-incidente.html)**: records times, decisions, personal data involved, who was notified, and what to improve afterward.
- **[30-minute drill](kit/en/10-simulado-30-min.html)**: trains the team with five crisis scenarios and a minute-by-minute script, without shutting anything down.
- **[Plan template and example](verificador/plano-modelo.json)**: offers a blank plan to fill out and a fictional clinic example to test the checker.
- **[Sheets in English and Spanish](kit/en/index.html)**: repeats the 10 sheets in English and Spanish, ready to print.

## Contents

- `guia/`: the guide page in PT, EN and ES.
- `kit/`: 10 printable sheets (HTML and Markdown); the other languages are in `kit/en/` and `kit/es/`.
- `verificador/`: `verifica.py` (Python 3, read-only, no network), `plano-modelo.json` and `plano-exemplo.json`. Use `--idioma en` for English messages.
- `tools/`: page generator.

## Notice

Free, open educational material (INEMA.CLUB). It does not guarantee security or replace technical or legal advice. Incidents involving personal data fall under Brazilian LGPD and ANPD rules: check current deadlines and rules on the ANPD website or with a professional.
