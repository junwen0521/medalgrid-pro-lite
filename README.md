# MedalGrid Pro Lite — Interactive Browser Playground for Unity Achievement, Player Stats & Toast Queue Engine

**▶ Try the playground:** https://junwen0521.github.io/medalgrid-pro-lite/

**🛒 Get MedalGrid Pro ($6.99):** https://wuyoung.gumroad.com/l/medalgrid-pro

This repository hosts the free browser playground for **MedalGrid Pro**, a zero-dependency pure-C# achievement, player stats, multi-tier milestone and toast queue engine for Unity (2021.3 LTS / 2022.3 LTS / Unity 6). The page is a single self-contained `index.html` that runs locally in your browser: no install, no account, no uploads.

## What you can try

- Click gameplay triggers (Defeat Enemy, Collect Gold, Boss No-Hit Clear, Daily Streak +1 / Break Streak, Speedrun Finish, and more) and watch typed stats climb
- See multi-tier Bronze / Silver / Gold / Platinum progress bars fill
- Reveal the secret achievement and unlock prerequisite chains retroactively
- Watch animated toast notifications queue in the top-right corner (priority, pause/resume, dismiss, coalesce)
- Claim rewards (claiming twice is blocked)
- Run the static validator, including on an injected broken database (duplicates, missing stats, cycles, bad tiers)
- Export and import Unity-identical JSON snapshots and database JSON, plus RFC 4180 CSV

## Honest scope

The playground is a JavaScript port of the MedalGrid Pro engine logic for demonstration. The Unity package (full C# source, Editor Studio, OnGUI demo, platform bridge interfaces) is sold separately. Toast visuals in Unity are up to you (uGUI / UI Toolkit / TextMeshPro), and no platform SDK is bundled.

**[Get MedalGrid Pro on Gumroad — $6.99](https://wuyoung.gumroad.com/l/medalgrid-pro)**
