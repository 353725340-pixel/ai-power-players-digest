# AI Power Players Digest Skill

A QoderWork skill for curating and pushing a daily digest of AI power players' latest essays, podcasts, and reports.

## What it does

This skill automates the daily "AI Power Players Digest" workflow:

1. Determines the current date.
2. Reads the URL deduplication ledger (`~/.qoderwork/power-players-sent-urls.txt`).
3. Web-researches fresh content from top AI researchers, CEOs, investors, and institutions.
4. Writes a compact, bilingual (English-then-Chinese) digest.
5. Sends the digest as a DingTalk direct message.
6. Updates the deduplication ledger with newly used podcast/report URLs.

## Install

Download `ai-power-players-digest.skill` from the latest release, then install it in QoderWork.

## File structure

```
.
├── README.md
└── SKILL.md
```

`SKILL.md` is the QoderWork skill manifest. Keep it in the repository root.

## Usage

Once installed, ask QoderWork:

> 执行今天的 AI Power Players Digest 推送

## License

MIT
