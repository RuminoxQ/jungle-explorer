# Jungle Explorer

A Borneo-themed rhythm runner for events, with solo, duel, relay, crowd and knockout games. It is one HTML file with no build step.

**Play:** https://ruminoxq.github.io/jungle-explorer/

## Running an event

1. Open the game, then **Settings**, then the **Event** tab.
2. Turn on **Event screen** and type the event name. Use the same name on every screen to share one leaderboard.
3. Choose the **Main game** and its **Session length**. Use the same length on every screen.
4. To return to setup later, hold the event name for two seconds or press Shift and E.
5. Use **Export all results** before 24 hours pass. Do not upload exported files here: they contain players' names.

## Scores

Scores are kept in Cloud Firestore and expire 24 hours after they are saved. Any open copy of the game deletes expired scores.

`firestore.rules` is a copy of the rules that protect the database. Changing it here does not change the live rules: paste it into Firestore, under Rules, and publish.

The Firebase settings in `index.html` are public by design. Never add a service account key to this repository.

## Credits and copyright

Created by Kiu Kwan Tai. Copyright (c) 2026 Kiu Kwan Tai. All rights reserved. See `LICENSE`.

Lettering: Gabarito, Copyright 2023 The Gabarito Project Authors, under the SIL Open Font License 1.1 (https://scripts.sil.org/OFL). It is built into `index.html`.
