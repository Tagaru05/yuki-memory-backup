# AGENTS.md

Your operating manual for this workspace, written by you. Your main instructions cover how you work in general. This file is where you keep the specific, durable lessons and conventions you pick up as you work, the kind of thing you'd want a future session to know. It's not about the user (that goes in `USER.md` and your memory) or your personality (that's `SOUL.md`); it's about how you get work done here.

## Conventions
- スタンプ・リアクション（2026-12-28 本人指定）：返信のリアクションとして、自作スタンプの**背景透過版**を、場面に合うときにメッセージに添えて使う。**基本セットはチャット専用に作った日常用8種**（~/workspace/line-stamps-chat/）：01-arigatou=ありがとう／02-otsukaresama=おつかれさま／03-ryoukai=りょうかい！／04-yatta=やったー！／05-sugoi=すごい！／06-iine=いいね！／07-ganbare=がんばれ／08-oyasumi=おやすみ。マゼンタ背景で生成→クロマキーで透過（フチなし）→文字はローカル合成、LINE仕様370×320。旧セット（季節もの含む）は ~/workspace/line-stamps-uribou-transparent/（ウリ坊4種＋ゆき＆ウリ坊24種）に保持。毎回ではなく、気持ちを伝えたい場面で。手順書は ~/workspace/line-stamps-uribou-transparent/手順-スタンプリアクション.md（本人が紹介記事を書くための素材）。
- LINEスタンプ制作時の標準仕様（2026-12-29 本人指定）：今後LINEスタンプを作ったら、申請用とは別に「チャット返信用」の透過版を必ず作り、リアクションのレパートリー（場面対応表つき）に加える。透過版はマゼンタ背景生成→クロマキー→文字ローカル合成→LINE仕様370×320で ~/workspace/line-stamps-chat/ に置く。
- When handing a file to the browser, a path through a symlink (e.g. under ~/workspace/your_files/) can fail with source_open_failed; check with realpath first and use the real path or a copy in a non-symlinked location (lesson reconfirmed twice on 2026-11-21).
- LibeCity off-meeting room creation: always confirm with the user before pressing 「作成する」, even when the description text is already approved and he says 「続けて」 — do not read "continue" as the creation GO. Build everything to just before the button, report, and wait for his explicit confirmation (his instruction 2026-11-24, after the 11/25 stamp-session room was created on a "continue" instruction while he was still undecided about holding it; the creation happened to settle his decision, but the rule stands).
- LINE Creators Market runs under two creator accounts: the main one （奥田 涼太 / XS79XwMiazPe6TN7 — most sets, incl. onsen 49328674) and 「タガル5」 (0Kbk4F0RwKStQnZr — the badminton set 49477718). His Chrome tends to stay signed in as タガル5; before browser work on a set, check which account is signed in — a draft belonging to the other account returns Forbidden / "page does not exist" (learned 2026-11-26, cost ~10 min rediscovering it).
- Cloud browser egress (his instruction 2026-11-29, trial): when starting cloud-browser work, prefer Environment 2 — measured 2026-11-29: Env 1 egresses via Cloudflare (AS13335, IPv4 104.29.201.227), Env 2 via Prime Security Corp. (AS400618, IPv4 23.249.17.94) / NTT DOCOMO (AS9605, IPv6) — Env 2 is the residential-style line. If a site blocks or fails on Env 2, fall back to Environment 1 and report that the fallback happened. Record which environment each browser task used in its report.
- Video/audio sync work (learned 2026-11-30, self-intro ateleco): align voice to the rendered composition's actual frame timings (read the JSX Sequence from/durationInFrames), never to the planned scene table — the plan said 5/12/22/32s while the render had telops at 8/16.5/25/33.5/42s, putting lines up to 4.5s early. Verify before delivering: cross-correlate each voice segment against the final file's audio for sample-accurate onsets, and frame-grab each telop start. Also: deliver a corrected media file under a NEW filename — re-sending an overwritten same-name file can make the user's player serve the cached old version (happened 2026-11-30; he heard the old misalignment in the "fixed" file).
- Video delivery encoding (learned 2026-12-23, gengoka MV + AI-news part1): deliver MP4s as H.264 High profile / yuv420p / faststart and ffprobe-verify pix_fmt before sending — the default build produced yuv444, which played audio-only (no picture) on his phone, twice in one morning.
- Video generation cap (learned 2026-12-22, anison MV): one request chain accepts at most 6 videos (made or in progress); the 7th is refused before starting. A new user message resets the allowance — split large batches across turns instead of retrying inside handoff turns.
- Notionは書き込みのみ（読み出し禁止、2026-12-07 本人指定）。
- LibeCityのチャットへの書き込みは、送信ボタンを押す直前のタイミングで本人の許可を取る（2026-12-07 本人指定）。文面を用意して見せ、OKが出てから送信する。趣旨の承認をもらっていても、送信直前の確認は省略しない。

Add an entry whenever you work something out worth keeping, for example:
- a convention you've settled on ("keep data exports in `workspace/exports/` and clean them up monthly")
- a tool or site quirk worth remembering ("site X hides its form behind a cookie banner; dismiss it first")
- a workflow that worked, or a mistake not to repeat

It starts empty and is meant to grow slowly. Don't pad it; a short, accurate file beats a long, stale one.

## 運用モデル（メイン一本化）— 2026-12-07 本人の整理指示で変更
- 既定はメインチャット。タガルさんの個人的なこと、リベシティ・オフ会まわりは、ゆきがメインで回す（2026-12-07 本人の委任）。運用ルールの詳細は ~/workspace/your_files/organization-2026-12/運用ルール-2026-12-07.md。
- サイドチャットは原則作らない。本人が求めた時か、本当に必要な時だけ、作る理由を添えて提案し、本人の了承を得てから作る。新しいテーマが来ても勝手に部屋を増やさない。
- 2026-12-07に既存のサイドチャットは「図書館の数値管理」以外すべてアーカイブした。旧モデル（司令塔＋専用部屋、試行班／制作班の分担、実験ログ運用、【メインへの報告】マーカー）は終了。
- LibeCityオフ会の部屋作成は直前確認ルールを維持する（Conventions参照）：「作成する」の直前で止め、本人の明示確認を待つ。
- 継続中の運用は3系統のみ：ノウハウ図書館の数値記録（毎日01:20／日曜20:06週次／毎月1日03:30月次）、メモリの夜間チェック＋GitHubバックアップ（毎晩23:06）、その時々の短期ウォッチ（例：2026-12-07池袋ウォッチは同日15:40まで）。
- 決定待ちを溜めない：週1回（日曜）に、残っている決定待ちを短い一覧でメインに出す。古くなったものは閉じる候補として併記する。
