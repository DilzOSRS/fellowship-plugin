# Playtest notes

Notes from playing, to sort into fixes and tuning after each playtest.

## Playtest 1 (2026-10-26, fresh save)

- **Bug, fixed:** logging out and back into the same account stopped all XP gains (committed `5ab7ca4`). Some XP from the playtest was lost to it.
- **Levelling felt slow.** The Adventurer reached level 9 (82,151 XP). Still to find out: did the whole climb feel slow, or mostly the last stretch?
  - Why the end drags: each early level costs 50% more than the last, so level 9 → 10 alone (38,444 XP) is a third of all the XP to level 10.
  - Fix options: flatten the early growth (e.g. 30% instead of 50%) so levels come more evenly, lower the total, or both.
  - **Decided 2026-10-26: keep the curve as it is for now.** The user will test more before changing it (the logout bug made this run feel slower than it is).
- **Design direction (user, 2026-10-26):** high levels should slow down a lot. Once you have a team, slower levels are fine, because you're spreading XP across more characters. Early levels should feel quick.
- **Bug, fixed 2026-10-27 (tested in-game): the panel still looked usable on the login screen.** Logging out unloads the team (the next login might be another account), but the panel kept showing the old cards, and their buttons did nothing. Now the panel shows "Log in to see your Fellowship" until you log in.
- **Coins and hiring pace (user, 2026-10-27).** After two days of play: 178 coins. Skiller prices (1,000 and 2,000 for the two coin hires) are probably fine, since characters shouldn't pour in.
  - **Direction:** a quick spike of new characters early is fun, but after that, every new character should feel earned and special.
  - Watch out: in the new expedition plan (`docs/future-design.md`), the Perimeter scout gives no coins. So early coins only come from Swamp Caves and bundles, and the first two Adventurer hires (100 coins each) are needed before Dorgeshuun. Check that the early spike still happens.
- **Cap Adventurers at 3 for now (user, 2026-10-27).** A 4th Adventurer is too much early on. More could unlock later (e.g. at a high Guild level). Today, Guild hires are unlimited (one per Guild level above 1).
  - Fits the new expedition plan: Dorgeshuun needs exactly 3 characters, so 3 Adventurers is just enough, and Skillers (up to 3) come after it.
  - Not built yet. To decide when building: what Guild levels give once all 3 Adventurers are hired, since hires would have nothing to spend on.
- **Bundles feel too rare (user, 2026-10-26).** Not a single bundle all day; opening things should happen more often. Idea: make bundles drop more often, but make the good loot inside rarer.
  - Why it's dry: the Generic Bundle is the only one that drops from normal play (10% per 100,000 OSRS XP, so about one per million XP). Slayer, clue, boss and raid bundles only drop from those activities.
  - Fix options: raise the Generic chance (e.g. 1 per 50,000–100,000 XP), and shift the rarity odds towards Common so a full set of good gear still takes time. Salvaging the extra Commons for coins gives them a use.
  - Watch out: more bundles fill the 10-slot storage faster. Check storage size and salvage value when tuning.
  - **Changed 2026-10-26 to test it:** Generic Bundle is now a 25% chance every 10,000 OSRS XP (about one per 40,000 XP, roughly 25 times more often). The loot inside is unchanged for now. Next to check: is opening them fun, does storage fill too fast, and should the odds lean more towards Common?
  - **This is a playtest setting, not the final number (user, 2026-10-26).** The final balance should land around **one bundle per 100,000 OSRS XP** (e.g. 100% every 100,000 XP, or a chance per smaller step that averages out to it). One per 40,000 XP is too generous for real play.
  - **Launch plan to keep it fair (user, 2026-10-26): two triggers that balance each other.** Bundles from every 100,000 XP *and* from OSRS level-ups. High-level players earn XP fast but rarely level up; low-level players earn less XP but level up constantly. Each side gets bundles from the trigger that suits them.
    - Level-ups need a **chance**, not a guaranteed bundle: early skill levels take minutes, so a new account could get dozens in its first hours. Draft: a small chance per level-up (e.g. 5–10%), to tune.
    - Maxed (99) skills never level up, so endgame players lean on the XP trigger. That's the intended split.
    - Already a Parking Lot idea ("More loot triggers: level-ups"); this makes it part of the launch balance.
  - **How often depends on what's inside (user, 2026-10-26).** If the Generic Bundle has very low odds of anything rare, it's fine for it to drop often: it's expected to be mostly low-level items to salvage for coins. So drop rate and loot odds get tuned together, not separately.
    - It all depends on the bundle system, which the user pictures as a mix of **MapleStory Classic drop tables, OSRS drops and clue scrolls**. Design that before settling the final rates. See also "Bundle loot pools" in `docs/future-design.md`.

## Playtest 2 (2026-10-30)

- **The Vyre felt very quick to get (user, 2026-10-30).** Its odds were not raised for testing: 1% per 1,000 XP in Morytania, all skills added together, so combat there (Attack/Strength plus Hitpoints, and sometimes Slayer) fills it fast. About 63% to have one by 100k Morytania XP. Could just be RNG. **Test it again later** to see if it still feels fast; if so, options are 0.2% per 1,000 XP, or counting non-combat XP only.

## Playtest 3 (2026-10-31, MacBook)

- **Short rests said "0 hours" (user, 2026-10-31).** The injury chat message only counted whole hours, so a 5-minute rest read "must rest for 0 hours" (and 1h 40m read "1 hours"). **Fixed the same day:** it now says e.g. "5 minutes", "1 hour" or "1 hour 40 minutes" (`Danger.describeRest`).

## Playtest 4 (2026-11-03, Windows PC)

- **Empty bundles shouldn't pop up (user, 2026-11-03).** When a bundle holds no item, skip the pop-up and only say in chat: "You opened a Basic Bundle and find 16 coins but no items this time." **Changed the same day** (not tested in-game yet, on `docs/test-checklist.md`).
- **The first Skiller is hard to get for combat players (user, 2026-11-03).** After the Swamp Caves rescue, Skillers only join from skilling XP (10% per 1,000 XP and per level-up), so someone doing lots of combat may never get one, and the tutorial stalls (Fortify needs a Skiller). The first Skiller needs other ways to join. Not decided yet.
  - Options floated (Claude, 2026-11-03): (1) the Swamp Caves rescue is the first Skiller; (2) combat XP also counts for the first Skiller at a lower rate (e.g. 2% per 1,000 vs 10% for skilling); (3) a safety net after a few Swamp Caves runs.
  - **The user's view:** all follower unlocks should come from in-game (OSRS) activity, so (1) and (3) don't fit. Combat XP is an option; the user is thinking it over.
- **Unclear when Skillers can join (user, 2026-11-04).** The user asked whether an expedition is needed before the first Skiller, or whether training skills is enough. Answer: Skillers only start joining after the first Swamp Caves run (the rescue), and Swamp Caves needs the first class advancement. Nothing in the game says so, so a player training skills early gets nothing and doesn't know why. Ties in with the first-Skiller note above.
