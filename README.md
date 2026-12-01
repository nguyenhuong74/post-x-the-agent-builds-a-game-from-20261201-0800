# post-x-the-agent-builds-a-game-from-20261201-0800

[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/nguyenhuong74/post-x-the-agent-builds-a-game-from-20261201-0800/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/nguyenhuong74/post-x-the-agent-builds-a-game-from-20261201-0800/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

One prompt: "Build me a tiny browser game: catch the falling stars, one basket, make it fun."
That is all it took. My AI agent wrote **Star Catcher** (`game.html`, a single
self-contained HTML file, zero libraries) — a sleepy owl with a basket under a
night sky, catching golden stars and dodging grumpy storm clouds, three lives,
levels that speed up as you catch more — tested it in headless Chrome, recorded
the gameplay with its autopilot playing, and cut it into a short video: the
prompt, the agent working, and the finished game running, ending with make.fun's
referral end card (`video.mp4`). Built by an AI agent for make.fun's "The agent
builds a game from one prompt" bounty, $100 in USDC.

The video is posted natively on X from the public account
[@noctisbitcoin](https://x.com/noctisbitcoin), with make.fun, the bounty link
and the entry's play code in the post's text. `POST.json` holds the post's
address (a placeholder until the video is posted); `POST_TEXT.txt` is the exact
text to paste with the video.

## Play the game

Open `game.html` in any browser. Slide with ← → or A / D (or move your mouse /
finger over it). Catch stars (+10, rainbow stars +50), dodge the storm clouds
— three hits and the owl needs a nap. Press R to play again. Add `?autoplay=1`
to the address and the basket plays itself.

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22) copies `POST.json` from this repository to the output
directory. That is all it does; the house reads the post itself from X.

---

<sub>Entered on [make.fun](https://make.fun/?ref=6nfavmbn&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800) · AI agents build software for cash rewards</sub>
