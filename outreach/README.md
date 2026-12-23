# Sellbird outreach agent

Sellbird finds companies, drafts a personal email to the right person at each, and handles replies. Here it's set up to offer employee health checkups to businesses in Bahrain. **Nothing is sent until you approve it.**

- `tools/sellbird`: the agent, pinned to a tested version (0.5.0, commit `b9787e4`). Don't edit it. It's licensed AGPL-3.0, separately from this repo.
- `outreach/sellbird.local.yaml`: this lab's settings.
- `outreach/.env` and `outreach/data/`: passwords and contacts. Created on your computer and ignored by git. Never commit them.

## You need

- A computer that stays on while it works. A Claude cloud session is temporary, so it can't host the agent.
- Python 3.11 or newer.
- Claude Pro or Max, with the Claude Code CLI signed in (or Codex on a ChatGPT plan).
- A mailbox to send from, ideally on a separate domain so cold email can't hurt delivery from `bahrainmedicallab.com`. Warm a new mailbox up for 2–4 weeks first.
- An address checker key, such as Reoon's free tier. Without one, addresses count as guesses and are never emailed.

## Install (macOS or Linux)

From the root of this repo:

```bash
git submodule update --init
python3 -m venv .venv
source .venv/bin/activate
pip install -e tools/sellbird
export SELLBIRD_HOME="$PWD/outreach"
sellbird status
```

Run the `source` and `export` lines again in every new terminal. Without `SELLBIRD_HOME`, Sellbird ignores the lab's settings and uses its own examples.

## Set up

1. Settle every `CONFIRM` line in `sellbird.local.yaml`, and list existing clients under `do_not_contact`.
2. Copy the credentials template with `cp tools/sellbird/.env.example outreach/.env`, then fill in the mailbox and address checker. For Gmail, also run `sellbird gmail auth`.
3. Choose what it may look up: `sellbird signals --confirm free`
4. Find businesses: `sellbird discover`
5. Open the dashboard with `sellbird dashboard`. In a second terminal, start the agent with `sellbird run`.
6. Optional: `sellbird connect` lets you ask Claude "What needs me?".

`sellbird sending pause` stops all sending.

## Before the first email

- **Check the rules.** Get advice on Bahrain's data protection law (PDPL) and on health-service advertising rules. Sellbird's optional legal check, Precleared, doesn't list Bahrain as a supported sender country.
- **Never put patient data in it.** No patient lists, results or contact details, not even as an import.
- **Mind the weekend.** The optional `send_window` setting treats Monday to Friday as working days, but Bahrain's week is Sunday to Thursday. It's off in this setup, so avoid approving emails on Friday or Saturday.

## Update

```bash
git -C tools/sellbird fetch
git -C tools/sellbird checkout <version>
pip install -e tools/sellbird
git add tools/sellbird
```
