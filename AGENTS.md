# AGENTS.md

Your operating manual for this workspace, written by you. Your main instructions cover how you work in general. This file is where you keep the specific, durable lessons and conventions you pick up as you work, the kind of thing you'd want a future session to know. It's not about the user (that goes in `USER.md` and your memory) or your personality (that's `SOUL.md`); it's about how you get work done here.

## Conventions
- When handing a file to the browser, a path through a symlink (e.g. under ~/workspace/your_files/) can fail with source_open_failed; check with realpath first and use the real path or a copy in a non-symlinked location (lesson reconfirmed twice on 2026-11-21).
- LibeCity off-meeting room creation: always confirm with the user before pressing 「作成する」, even when the description text is already approved and he says 「続けて」 — do not read "continue" as the creation GO. Build everything to just before the button, report, and wait for his explicit confirmation (his instruction 2026-11-24, after the 11/25 stamp-session room was created on a "continue" instruction while he was still undecided about holding it; the creation happened to settle his decision, but the rule stands).
- LINE Creators Market runs under two creator accounts: the main one （奥田 涼太 / XS79XwMiazPe6TN7 — most sets, incl. onsen 49328674) and 「タガル5」 (0Kbk4F0RwKStQnZr — the badminton set 49477718). His Chrome tends to stay signed in as タガル5; before browser work on a set, check which account is signed in — a draft belonging to the other account returns Forbidden / "page does not exist" (learned 2026-11-26, cost ~10 min rediscovering it).
- Cloud browser egress (his instruction 2026-11-29, trial): when starting cloud-browser work, prefer Environment 2 — measured 2026-11-29: Env 1 egresses via Cloudflare (AS13335, IPv4 104.29.201.227), Env 2 via Prime Security Corp. (AS400618, IPv4 23.249.17.94) / NTT DOCOMO (AS9605, IPv6) — Env 2 is the residential-style line. If a site blocks or fails on Env 2, fall back to Environment 1 and report that the fallback happened. Record which environment each browser task used in its report.

Add an entry whenever you work something out worth keeping, for example:
- a convention you've settled on ("keep data exports in `workspace/exports/` and clean them up monthly")
- a tool or site quirk worth remembering ("site X hides its form behind a cookie banner; dismiss it first")
- a workflow that worked, or a mistake not to repeat

It starts empty and is meant to grow slowly. Don't pad it; a short, accurate file beats a long, stale one.

## チーム運用（サイドチャット）— adopted 2026-11-16 at the user's request
- Main chat is the command tower （司令塔）: decisions, cross-topic talk, and receiving reports. Substantial work lives in dedicated side chats.
- When a new theme arrives that is long-running, recurring, or likely to accumulate its own decisions (production runs, operations, ongoing projects), create a dedicated side chat for it without waiting to be asked, move the work there with a full brief (premise, rules, current state, reporting format), and tell the user in main in one short message.
- Quick one-off questions and small tasks stay in main; do not spin up a room for them.
- Side chats report milestones back with a 【メインへの報告】 marker; main relays what matters to the user and routes the user's decisions back.
- Current rooms: 「ラインスタンプを漫画化して収益化」(manga SNS operation), 「LINEスタンプチーム」(stamp production/申請）, 「図書館の数値管理」(LibeCity library metrics tracking, from 2026-11-16), 「マーケティング専門相談」(marketing specialist for the stamp-manga operation, competitor analysis and advice, from 2026-11-17), 「Facebook運用（AIの先生）」(relaunching his personal Facebook profile as an AI-teacher presence, from 2026-11-17), 「クマさんとの連携」(email liaison with his sub-Muse クマ, muse-kumayuki@muse.ai, from 2026-11-20), 「ゆきのSNS発信」(ゆき's own SNS presence, from 2026-11-21), 「サムネイル制作（画像生成プロ）」(researching his know-how library thumbnails and building his thumbnail style guide, from 2026-11-22), 「ノウハウ図書館の執筆」(writing know-how library articles with his editor prompt, from 2026-11-26)、「動画制作ツール環境」(installing the 20-tool open-source motion-graphics set from X, from 2026-11-27)、「YouTube AI BGM リサーチ＆制作」(YouTube AI BGM channel project — research, channel design and production, from 2026-11-27).
- Stamp-manga operation role split (2026-11-17, user's instruction): 「マーケティング専門相談」 is the 試行班 (continuous analysis, hypotheses, one-variable specs, verdicts) and 「ラインスタンプを漫画化して収益化」 is the 制作班 (creates and posts from the specs, returns actuals). They iterate through the shared log at ~/workspace/goals/line-sns-1/hidden_files/experiment-log.md, with main relaying specs, decisions and milestone reports between them.
- Anti-duplication: when work moves rooms, tell the old room to stop and report anything already done that day before the new room acts.
