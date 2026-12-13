<p align="center">
  <img src="docs/images/banner.svg" alt="SuperCycleTracker" width="100%">
</p>

<h1 align="center">SuperCycleTracker</h1>

<p align="center">
  <a href="https://github.com/GeiserX/SuperCycleTracker/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/GeiserX/SuperCycleTracker/ci.yml?style=flat-square&label=CI" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/GeiserX/SuperCycleTracker?style=flat-square" alt="License"></a>
</p>

SuperCycleTracker is a menstrual cycle tracker that lives in a Telegram group. It asks on the days a period is likely, logs flow, pain and symptoms from buttons or a plain reply, learns each person's cycle to predict the next one, and keeps every record in a private git repo you own. Built for one household; the bot talks Spanish to its users while the code and docs are English.

## Features

- Asks in the evening on the days her period is likely, based on her past cycles. One tap answers.
- Checks in daily while the period lasts, up to day 7 (her setting) or until she says it stopped, and asks once more for days that slipped by. When a period starts, it also asks how the evening before went.
- Logs flow, pain from 0 to 10, symptoms and a short note, from buttons or from her own words.
- She changes the ask hour from the chat, in words or with `/hora 21:30`; the bot commits the profile change itself.
- Predicts the next period from the logged history, and says so when a period closes.
- Imports an Apple Health export to seed the history.
- In the group it reads replies to the bot, answers to its questions, commands, and messages that mention it when Telegram delivers them; as a group admin it reads all of her messages. Voice notes from her or an admin are always heard, when the plugin can transcribe, and their photos, videos, stickers and files of any kind always reach the assistant. It also answers private chats with her or an admin.
- Works without any AI: buttons and `/anotar` write records directly. An optional assistant plugin reads free text and answers questions.
- The assistant reads the shared assistant principles first, in English or Spanish (`supercycletracker/principles/`): twelve rules on whom it answers, buttons, offers, privacy and honest results. The bot's own rules in `rules.md` follow them and only add what is specific to tracking a cycle. The files are copied unchanged from the shared text, and a test pins their hashes.
- The bot marks messages it will answer with an eyes reaction. It groups bursts into one answer. A message or edit that arrives while it works joins that answer if the assistant takes it in; otherwise it goes with the next turn. Records the assistant writes are applied directly; an action it asks to take waits for Approve or Reject. Two calendar taps count as that approval: a reminder's calendar button approves the turn's first calendar entry only if that entry starts within 60 seconds of the reminder's time, whatever its title (an entry outside that window uses up the tap and still waits for Approve), and the plan's calendar button approves the entries it listed, matched exactly. Taps are checked in the order they were made. When a reminder tap comes before a plan tap in the same turn, the reminder's tap takes the turn's first entry, so that entry waits for Approve unless it starts within 60 seconds of the reminder's time, even if it matches a plan entry. When the plan tap comes first, an entry that matches the plan is approved without using up the reminder's tap, so the reminder's tap goes to the first entry the plan did not approve.
- Optionally reads the rest of the group as context, marked as not addressed to it, and keeps a chat log so a fresh conversation starts from the last two weeks of the chat. A remark between people is never taken as an order.
- With `answer_scope: all`, even messages without a mention from her or an admin get a reply or a reaction. A thumbs-up acknowledges a message, and an eyes reaction marks it as read.
- Offers what it can do instead of doing it unasked: a reminder here or in her calendar, or the predicted phases and next period as calendar entries, with buttons. Without an answer nothing happens, and `/recordatorios` lists and cancels the reminders set.
- Every string is translatable. English and Spanish ship.
- Keeps the records in a private git repository you own, one commit per check-in, with `/deshacer` as undo.

## Quick start

The app runs from a data directory: a checkout of your private data repository.

```
data/
  cycle/profile.yaml   who this is and how the bot talks (you edit it)
  cycle/log.jsonl      the records (the bot writes and commits it)
  plugins/             the optional assistant plugin
  state/               bot plumbing, git-ignored
```

Create a bot with BotFather, add it to the group, then:

```sh
uv sync
uv run sct check --data ./data                 # profile and every log line
uv run sct predict --data ./data               # the prediction for today
uv run sct import-apple-health export.zip --data ./data --dry-run
TELEGRAM_BOT_TOKEN=... uv run sct say --data ./data --ask   # a test card in the group
TELEGRAM_BOT_TOKEN=... SCT_GIT_TOKEN=... uv run sct run --data ./data
```

Or with Docker, the data directory mounted at `/data` and owned by uid 1000:

```sh
docker run -d --name supercycletracker \
  -e TELEGRAM_BOT_TOKEN -e SCT_GIT_TOKEN -e TZ=Europe/Madrid \
  -v "$PWD/data:/data" drumsergio/supercycletracker:0.4.7
```

Only one process may poll a bot token. `sct say` does not poll, so it is safe beside the running bot.

| variable | meaning |
|---|---|
| `SCT_DATA` | the data directory (default `/data`): a checkout, or a folder inside one (mount the whole checkout) |
| `TELEGRAM_BOT_TOKEN` | the bot token |
| `SCT_GIT_TOKEN` | a token that can push to the data repository, sent as an `Authorization` header |
| `TZ` | the container timezone; dates follow `profile.timezone` |

## Profile

`cycle/profile.yaml`. Unknown keys are ignored.

```yaml
name: Lucía
birth_date: 1993-05-02
timezone: Europe/Madrid
language: es
ask_at: "21:00"             # between 05:00 and 23:59
period_max_day: 7           # optional, 3..14: the last period day asked about daily
telegram:
  chat_id: -100123          # the group
  user_id: 111              # whose cycle this is
  username: lucia_example   # optional: lets the reply box open on her phone by itself
  admins: {222: Marta}      # may use /estado, /nuevo, /presentacion and log for her
  history_scope: asked      # asked | all: all keeps the group's other messages as context
  answer_scope: asked       # asked | all: all answers her and the admins' group texts with no mention,
                            # with a reaction when that is enough (needs privacy off or admin)
  history_days: 14          # the chat log a fresh assistant conversation starts from
  style: |                  # the bot's voice in the chat, read after the formatting rules
    Warm and discreet. No stickers when she is in pain or worried.
  sticker_set: ""           # a Telegram sticker set answers may send from; empty: no stickers
  photo_hosts: []           # hosts answers may send an image from by its address; none: no photos.
                            # Telegram fetches it with no tap: only hosts you trust, or a page the
                            # assistant reads could send the chat's data to a server in the URL
assistant:                  # optional; without it the bot is buttons and commands only
  plugin: plugins/assistant.py
  timeout_s: 600
  model: null
  instructions: ""          # appended to the assistant's rules
calendar:                   # optional; for a plugin that can reach her calendar
  events: false             # offer the predicted phases and next period as calendar entries
  reminders: false          # a reminder can also go in the calendar
  titles: {}                # e.g. {luteal: "Fase lútea", follicular: ""}; "" leaves one out
```

## Commands

| command | who | does |
|---|---|---|
| `/hoy` `[texto]` | her, admins | today's card; with text, the text goes to the assistant |
| `/resumen` | her, admins | last period, recent cycles, usual length, next window |
| `/anotar ayer mucho 6 calambres` | her, admins | note a day without the assistant |
| `/hora 21:30` | her, admins | change the hour of the daily question |
| `/deshacer` | her, admins | undo the last check-in |
| `/recordatorios` | her, admins | the reminders to come, each with a button to cancel it |
| `/ayuda` | her, admins | the list |
| `/estado` | admins | phase, today's question, the assistant, git sync |
| `/nuevo` | admins | start a fresh assistant conversation |
| `/presentacion` | admins | post the introduction |

English aliases work too: `/today`, `/summary`, `/log`, `/time`, `/undo`, `/reminders`, `/help`, `/status`, `/new`, `/about`. `sct say --intro` posts the introduction from the host.

## The assistant plugin

The assistant is an optional Python plugin. The [plugin contract](docs/DESIGN.md#6-the-plugin-contract-public-app--assistant-plugin) describes the interface. The [example plugin](tests/fixtures/fake_plugin.py) shows requests, replies, and actions.

## Useful tools & discounts

If you want to run the bot for your household on a server of your own, these pair well with it:

- **[Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB)** — a VPS to run the bot around the clock; **up to 20% off** your first 12+ month plan (new customers, code `ZETQINFOOMAB`).
- **[Railway](https://railway.com?referralCode=QfZlHJ)** — run the bot with no server to look after; **$20 credit** when you upgrade to a paid plan.
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — another project by the same author: a self-hosted dashboard that puts idle homelab hardware to work.
- More tools and discounts across GeiserX projects: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Some links above may be affiliate links — if you use them, the author may earn a small commission at no extra cost to you, which helps keep this project maintained. Direct support: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## License

[AGPL-3.0-or-later](LICENSE)
