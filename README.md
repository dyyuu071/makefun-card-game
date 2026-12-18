# Emberfall Duels

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000) [![rank](https://make.fun/badge/best-card-game-20261218-0000/dyyuu071/makefun-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000) [![reward](https://make.fun/badge/best-card-game-20261218-0000/dyyuu071/makefun-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original lantern-lit card duel against the Warden of Ash. Static
canvas game, no assets, no network: serve `game/` and open `index.html`.

- 20 original creatures with costs, attack/health, suits and abilities:
  Guard (must be attacked first), Swift (attacks immediately), ping,
  heal, draw and burn effects.
- Mana grows each turn; play from hand (click or keys 1-8), click a
  ready creature then a target, END TURN (or Space) hands over to the AI.
- AI opponent plays its hand, respects Guard, trades favourably and
  races face when ahead. Fatigue when decks run out. Win/loss screens,
  particles, floating damage, WebAudio effects, all art original canvas.

v3: 28-card pool with 4 spells (Ember Barrage, Lantern Blessing, Ashen
Edict, Second Dawn), Kindle suit-chain bonus (+1/+1 when playing the
same suit consecutively), three difficulties (Ember/Ash/Inferno),
battle log, 5-card opening hand and a shuffled full-pool deck.

v4: legal-target highlighting (pulsing red on attackable Guards/Warden),
hover card preview, smarter Warden AI (lethal detection, value trades,
pre-combat Ember Bolt sniping), session win/loss record, M to mute.
