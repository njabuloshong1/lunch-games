# Lunch Games 午餐派對遊戲

Party games for a work lunch. One screen hosts, everyone plays on their phone. English and Traditional Chinese.

Play: https://njabuloshong1.github.io/lunch-games/

1. On the TV or laptop, open https://njabuloshong1.github.io/lunch-games/?host and choose **Host**. (The plain address without `?host` shows only the join form, for players.) A QR code and a 4-letter code appear.
2. Everyone scans the QR code, types their name and taps **Join**.
3. Pick a game from the tabs at the top of the main screen.

Games:
- **Number bingo 數字賓果**: 75-ball bingo. Each phone gets a card, the main screen calls the balls (by button or automatically, with voice), and BINGO claims are checked automatically.
- **Live quiz 即時問答**: questions on the main screen, answers on phones, faster correct answers score more. Comes with sample questions; you can paste your own (`Question | A | B | C | D | correct letter`).
- **Two truths and a lie 兩真一假**: everyone writes 3 facts about themselves and the group guesses the lie.
- **Star tic-tac-toe 井字棋**: two people play on their phones and everyone else watches. Standalone version: https://github.com/njabuloshong1/Rectangular-tic-tac-toe-game
- **Team rock paper scissors 團隊剪刀石頭布**: players are split into 2 to 4 color teams. Each round everyone picks on their phone and the team plays the majority move. Best of 5 rounds.
- **Lucky draw 幸運抽獎**: everyone who joins is on the prize wheel automatically. You can add extra names and a list of prizes, and winners can leave the wheel after they win.
- **Tap race 狂點大賽**: everyone taps their phone as fast as they can for 5 to 30 seconds. The top 5 show live on the main screen.
- **Stop the timer 停在剛剛好**: the host picks a target time and a hidden timer starts on every phone at once. The person who stops closest to the target wins.
- **Hot potato 燙手山芋**: bombs land on random phones. Tap the bomb 3 times to throw it on. When the secret fuse runs out, whoever is holding a bomb is out.
- **Musical chairs 搶椅子**: a song plays from a YouTube list you can edit (or built-in tunes, or your own song where you press STOP). When it stops, everyone taps SIT on their phone. The host sets how many seats are removed each round (1, 2, 3, 5, 10, half, or any number). The slowest are out.

Online play uses WebRTC through the free PeerJS server. Keep the main screen open during the games.

## Quiz questions

The quiz reads its question sets from `questions.txt` in this repo, so you can prepare them ahead of time from any device: open `questions.txt` on GitHub, click the pencil icon, edit, and commit.

```
## Set D: Our team
When was our company founded? | 2001 | 2005 | 2010 | 2015 | B
Who has worked here the longest? | Ana | Ben | Chen | Dana | C
```

- `## ` starts a new set (the rest of the line is its name).
- One question per line: question, 2 to 4 answers, then the letter of the correct answer, separated by `|`.
- Optional Chinese after ` // `, e.g. `Mars // 火星`.

On the main screen, pick a set and press Play. When a set ends, press **Next set** to go straight to the next one. You can also edit questions on the main screen (Quiz, Edit questions); those are saved only on that computer.
