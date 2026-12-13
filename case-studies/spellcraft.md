# Spellcraft: a Game Boy-style creature battler

- **What it is:** a browser game in the style of a classic handheld. You're a young wizard with a familiar beast. Beasts fight turn-based battles, and you step in with spells through a quick mind-game duel.
- **My role:** designer and producer of a solo side project, built with AI coding agents.
- **Status:** Chapter One is playable start to finish: village, route, academy and a boss fight. It runs in the browser with no install.

<p>
  <img src="../images/spellcraft/route.png" width="30%" alt="Overworld: the route out of the village">
  <img src="../images/spellcraft/trainer.png" width="30%" alt="A trainer challenges the player">
  <img src="../images/spellcraft/battle.png" width="30%" alt="Battle screen with Focus meter and Spell option">
</p>

## Why it's here

It's a game, but the work is product work: designing a system people learn without a manual, balancing it with data, and cutting scope to ship a complete first chapter instead of a half-built world.

## Design decisions

**One new idea on a familiar base.** Creature battles are a format players already know, so the game spends its novelty in one place: the **spell duel**. Every few turns your Focus meter fills and you can cast. Both sides secretly pick Stun, Disarm or Shield (rock, paper, scissors), and the winner swings the fight.

**Make the mind game readable.** Before you pick, the opponent shows a *tell* ("their wand tip crackles..."). Each opponent has their own honesty rate and habits, so players learn to read people, not just type matchups.

**Let your play style choose your house.** At the end of Chapter One, the house you join is decided by how you played: mostly Stun, Shield or Disarm, or catching a lot of beasts. Players get a reward without filling in a personality quiz.

**Balance for the worst case, with numbers.** A required battle can't be one you lose because of which starter you picked or because you didn't catch anything. I wrote a **balance simulator** that runs thousands of battles for each starter against each trainer with no spells and no items. Each fight is tuned to a target: the first trainer goes down in three hits, the second is about a 95% win, and the boss is about 90% after a little training.

**Cut the engine.** The first version used a game engine. When the design settled on a strict 160×144, four-shade look, a small custom engine turned out to be simpler than fighting the engine's defaults, so I dropped it.

## Stack

TypeScript · HTML5 Canvas (custom engine, no framework) · Vite · browser saves (localStorage)
