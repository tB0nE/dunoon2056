# AgentTerminal: Narrat Engine Bug Tracker

This document tracks current engine and script errors identified during playtesting.

## 1. Critical Runtime Errors (Crashes)
- [x] **Missing Quest Objectives:** The engine crashes when `start_objective` or `complete_objective` is called for an ID not defined in `quests.yaml`.
    - *Missing IDs:* `find_mama_nomi`, `fix_implant`, `recover_memories`, `hidden_partition`, `find_culprits`.
    - *Cause:* `sync_narrat_config` tool only detects the Quest ID, not the specific Objective IDs.
- [x] **Missing Audio Assets:** Scripts call `play sound` or `play music` for IDs not defined in `audio.yaml`.
    - *Missing IDs:* `static_burst`, `ambient_dunoon`, `amb_township`, `door_creak`, `amb_township_day`, `clothing`.

## 2. Map & UI Issues
- [x] **Map Options Not Appearing:** After exiting the shack, the map screen loads but buttons/options are missing or non-functional.
    - *Cause:* Buttons were defined with `hidden: true` in the YAML config. Removed and verified.

## 3. Visual & Translation Warnings
- [/] **Missing Translation Keys:** Many "missingKey" warnings in the console. 
    - *Note:* While usually non-fatal, they indicate the engine is looking for localized strings that don't exist. Added basic structure, but requires ongoing key mapping.
- [x] **Missing Placeholder Images:** Although basic ones were created, some specific ones like `img/backgrounds/transition.png` were failing to load due to extension mismatches (.png vs .webp).

## 4. Automation Improvements
- [x] **`sync_narrat_config` Enhancement:** Needs to parse the *second* argument of objective commands to populate the YAML correctly.
- [x] **Audio Sync:** Need a pattern to detect `play music/sound` and add them to `audio.yaml`.
