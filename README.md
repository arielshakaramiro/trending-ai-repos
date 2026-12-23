# Trending AI Repos Tracker

A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising** and **which languages dominate**.

Every morning a GitHub Actions workflow reads the GitHub trending page, looks up each repository's topics, flags the AI-related ones, and appends the day to a CSV. Every Monday the previous week is analyzed and saved as a report with charts. The section below refreshes daily with today's list and the week so far.

## Live view

<!-- TRACKER_START -->
### 🔥 AI repos trending today · 2026-12-23

16 of 20 trending repositories are AI-related.

| # | Repo | Language | ⭐ today | ⭐ total | Topics |
|--:|---|---|--:|--:|---|
| 1 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)<br><sub>Star NVIDIA / NOCA NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for des…</sub> | Python | 2,518 | 9,736 | – |
| 3 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)<br><sub>Star deepseek-ai / 3FS A high-performance distributed file system designed to address the …</sub> | C++ | 568 | 12,331 | `ai-infra` `distributed-file-system` `erasure-coding` `kvcache` |
| 4 | [google/skills](https://github.com/google/skills)<br><sub>Star google / skills Agent Skills for Google products and technologies</sub> | Python | 117 | 26,903 | `google` `googlecloud` `skills` |
| 5 | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)<br><sub>Sponsor Star sickn33 / agentic-awesome-skills 3,913+ reusable AI agent skills for Claude C…</sub> | Python | 828 | 54,408 | `agent-skills` `agentic-skills` `ai-agent-skills` `ai-agents` |
| 6 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)<br><sub>Star HKUDS / Vibe-Trading "Vibe-Trading: Your Personal Trading Agent"</sub> | Python | 838 | 42,726 | `ai-agent` `algorithmic-trading` `backtesting` `fintech` |
| 7 | [NVIDIA/garak](https://github.com/NVIDIA/garak)<br><sub>Star NVIDIA / garak the LLM vulnerability scanner</sub> | Python | 1,025 | 12,679 | `ai` `llm-evaluation` `llm-security` `security-scanners` |
| 9 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review)<br><sub>Star alibaba / open-code-review Secure, fast, efficient, battle-tested at Alibaba's scale.…</sub> | Go | 63 | 60,152 | `agent` `agent-skills` `code-review` `code-review-assistant` |
| 10 | [openhackai/OpenHack](https://github.com/openhackai/OpenHack)<br><sub>Star openhackai / OpenHack The #1 Open Source Pentest Harness</sub> | TypeScript | 1,089 | 5,287 | `agents` `ai` `cybersecurity` `hacking` |
| 11 | [MengTo/Skills](https://github.com/MengTo/Skills)<br><sub>Star MengTo / Skills Agent skills for designers and builders using Codex, Claude, Cursor, …</sub> | HTML | 920 | 13,346 | – |
| 12 | [1jehuang/jcode](https://github.com/1jehuang/jcode)<br><sub>Sponsor Star 1jehuang / jcode High performance coding agent harness written in Rust, built…</sub> | Rust | 338 | 23,826 | `ai` `ai-agent` `ai-coding-agent` `claude` |
| 14 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)<br><sub>Star nextlevelbuilder / ui-ux-pro-max-skill An AI skill that provides design intelligence …</sub> | Python | 432 | 167,755 | `ai-skills` `antigravity` `claude` `claude-code` |
| 15 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog)<br><sub>Sponsor Star fastrepl / anarlog Open-source, local-first AI notepad for private meetings. …</sub> | Rust | 802 | 13,462 | `ai-notetaker` `byok` `gpui` `local-first` |
| 16 | [earendil-works/pi](https://github.com/earendil-works/pi)<br><sub>Star earendil-works / pi AI agent toolkit: unified LLM API, agent loop, TUI, coding agent …</sub> | TypeScript | 321 | 128,713 | – |
| 17 | [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev)<br><sub>Star Jakubantalik / transitions.dev UI motion agent, a library of 43+ crafted transitions,…</sub> | HTML | 127 | 7,647 | `design` `motion` `motionskill` `product` |
| 19 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)<br><sub>Sponsor Star Leonxlnx / cinetic Cinematic launch films and motion design from code, direct…</sub> | TypeScript | 1,949 | 10,910 | `agent-skills` `claude-code` `claude-skills` `launch-video` |
| 20 | [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)<br><sub>Sponsor Star hacksider / Deep-Live-Cam real time face swap and one-click video deepfake wi…</sub> | Python | 417 | 101,020 | `ai` `ai-deep-fake` `ai-face` `ai-webcam` |

### 📊 This week so far · 2026-W52

#### Summary

- **24** distinct AI repos trended over 3 day(s) (last week: 27)
- AI share of all trending slots: **80%** (+11 pts vs last week)
- Dominant language: **Python** (46% of AI repos)
- Rising topics: `claude-skills` (+2), `ui-design` (+2), `agent-skills` (+1), `developer-tools` (+1), `local-first` (+1)
- New this week: `ui-design`

#### Languages

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/2026-W52-languages-dark.png"><img alt="Languages of trending AI repos" src="charts/2026-W52-languages.png"></picture>

| Language | Repos | Share | Last week |
|---|--:|--:|--:|
| Python | 11 | 46% | 11 |
| TypeScript | 4 | 17% | 3 |
| JavaScript | 2 | 8% | 3 |
| Rust | 2 | 8% | 2 |
| HTML | 2 | 8% | 1 |
| C | 1 | 4% | 1 |
| C++ | 1 | 4% | 0 |
| Go | 1 | 4% | 1 |

#### Topics

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/2026-W52-topics-dark.png"><img alt="Topic movers" src="charts/2026-W52-topics.png"></picture>

| Topic | Repos this week |
|---|--:|
| `mcp` | 8 |
| `agent-skills` | 5 |
| `ai-agents` | 5 |
| `claude-code` | 5 |
| `claude-skills` | 3 |
| `ai-agent` | 3 |
| `claude` | 3 |
| `model-context-protocol` | 2 |
| `rust` | 2 |
| `developer-tools` | 2 |
| `kiro` | 2 |
| `antigravity` | 2 |

#### Most persistent AI repos

| Repo | Language | Days trending | Stars gained | Total stars |
|---|---|--:|--:|--:|
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | TypeScript | 3 | 5,244 | 10,910 |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | TypeScript | 3 | 2,734 | 5,287 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | 3 | 2,194 | 54,408 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | 3 | 2,128 | 13,462 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | 3 | 960 | 23,826 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Python | 2 | 2,299 | 133,720 |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | Python | 2 | 1,703 | 12,679 |
| [MengTo/Skills](https://github.com/MengTo/Skills) | HTML | 2 | 1,425 | 13,346 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 2 | 1,149 | 42,726 |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | 2 | 964 | 12,331 |

➡️ Last full weekly analysis: [2026-W51](reports/weekly/2026-W51.md) · [all reports](reports/weekly)

_Tracking since 2026-10-01 · 81 day(s) of data · [raw data](data/trending.csv)_
<!-- TRACKER_END -->

## How it works

```
github.com/trending ──► GitHub API (topics, license, created) ──► AI classifier ──► data/trending.csv
                                                                                        │
                                              reports/weekly/YYYY-Www.md + charts ◄─────┘
```

1. **Collect.** Reads the daily [GitHub trending](https://github.com/trending) list (all languages) and records rank, stars, stars gained today, and language for every repository.
2. **Enrich.** Fetches each repository's topics, creation date and license from the GitHub REST API.
3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision`, ...) or its name and description match AI keywords. All trending repos are stored, so the AI share of trending can be measured too.
4. **Analyze weekly.** For each finished ISO week (Monday–Sunday):
   - **Languages**: distinct AI repos per primary language, with last week for comparison
   - **Topics**: repos per topic, plus *movers* (biggest gains and drops vs last week) and topics that are new this week. Generic tags like `ai` or `python` are left out, so the movement shows what people are actually building.
   - **Most persistent repos**: AI repos that stayed on the trending list the most days, with stars gained
5. **Fallback.** If GitHub changes the trending page and it can no longer be parsed, the run falls back to the official Search API (new repos with AI topics gaining stars fast) and marks those rows as `search-fallback`, so a day is never empty.

## Data

`data/trending.csv`, one row per repository per day:

| Column | Meaning |
|--------|---------|
| `date`, `rank` | Day (WIB) and position on the trending list |
| `repo` | `owner/name` |
| `description`, `language`, `topics`, `license`, `created_at` | Repository metadata |
| `stars`, `forks`, `stars_today` | Totals and stars gained that day |
| `is_ai` | `1` if classified as AI-related |
| `source` | `trending` or `search-fallback` |

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/arielshakaramiro/trending-ai-repos/main/data/trending.csv")
ai = df[df.is_ai == 1]
ai.groupby("language").repo.nunique().sort_values(ascending=False).head(10)
```

## Setup

1. Push this repository to GitHub. No secrets are needed: the workflow uses the built-in `GITHUB_TOKEN` for API calls.
2. **Actions → Daily Trending Snapshot → Run workflow** for the first run.

The first full weekly report appears on the Monday after the first complete week of data. Until then, the live view above shows the week-to-date analysis.

## Run locally

```bash
pip install -r requirements.txt
export GITHUB_TOKEN=ghp_...   # optional, raises the API rate limit
python tracker.py
```

## Customize

`config.json`:

- `ai_topics` / `ai_keywords`: what counts as AI
- `generic_topics`: tags ignored in topic analysis
- `trending_pages`: `[""]` is the all-languages list. Adding e.g. `"python"` also reads that language's list, which finds more repos but skews the language analysis toward the languages you add.
- `since`: `daily`, `weekly` or `monthly`

## License

MIT. Repository data comes from GitHub; each listed project keeps its own license.
