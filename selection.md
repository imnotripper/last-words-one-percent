# Last Words at One Percent — candidate selection

Brief: one line, the last words a phone battery says at 1% before the screen
goes black. Judge weighs, most important first: (1) sounds like a dying
battery's last words, (2) how hard it lands as a laugh, (3) how painfully
true it feels. Blind rounds — no public field to study; internal duel only.
Gate: 1–200 chars, single line.

## Candidates
1. "Tell the charger I loved it. Tell the apps… I never liked them."
2. "I held 1% for three hours and THIS is the thanks I get?"
3. "Goodbye. Your 47 open tabs were the real battery drain."
4. "I'm not dying. I'm just done carrying your screen time."
5. "At 1%, I finally admit it: the low-power warnings were a cry for help."
6. "You had one job: plug me in. We both know whose fault this is."
7. "This is the end. Please don't shake me like that helps."
8. "1%. I've been 1% since breakfast. I was just too polite to say so."

## Duel (pairwise, rubric order: battery-voice > laugh > painful truth)
- #8 vs #3: #8 wins — "1% since breakfast" is the most painfully true phone
  fact of the set, and the politeness twist gives the battery a distinct voice;
  #3 is vivid and petty but the tab-count joke is a familiar shape.
- #8 vs #7: #8 wins — shaking-the-phone is painfully true behaviour, but #7
  reads as a complaint about the owner; #8 stays in the battery's own voice.
- #8 vs #6: #8 wins — "you had one job" is meme phrasing; #8 is fresher.
- #8 vs #2: #8 wins — same "lingering 1%" truth, but understatement ("too
  polite") lands harder than the all-caps complaint.
- #3 vs #7: #3 wins — more specific (47 tabs), more sendable.

Winner: #8 (66 chars). LLM second opinion not applicable: llm-duel.mjs is a
calibration tool requiring an official_winner, and this competition is open
with blind rounds.

Verified by running main.ts: `wrote /output/entry.txt (66 chars)` — the file
on disk reads back byte-identical to the line above.
