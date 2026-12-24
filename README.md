# Grow Attack Helper

A planner for the attacks and fusions in the Android game **Grow!**. It helps you choose
which attacks to pick during a run so that you end up with the strongest set of fusions
for your slots.

**Try it online:** https://rikrose.github.io/grow-attack-helper/
**Download it:** [index.html](https://raw.githubusercontent.com/rikrose/grow-attack-helper/main/index.html)
(right-click the link and choose **Save link as…**)

This is an unofficial fan tool. It is not made by or connected to the developers of Grow!.

## Who it is for

Players of Grow! who want help with these questions during a run:

- Which of the attacks on offer should I pick?
- Which fusions can I make now, and should I make them?
- What is the best set of attacks I can still get with my slots?
- Which Matrix, Core, Heart and Elements give the most XP, Matter or Endergy?

## Download it and use it offline

The whole app is a **single HTML file**, `index.html`. Download it, then open it in any
modern browser on your phone or computer. It works with no internet connection.

**Downloading is the recommended way to use it.** I do not need or want any of your data:

- The page sends nothing anywhere. It has no analytics, no tracking, no ads, no accounts
  and no network requests.
- Your settings and your current run are kept only in your own browser's local storage.
- The online copy on GitHub Pages is the same file, for people who want to try it first.
  GitHub hosts that copy, so GitHub's own server logs apply to it. A downloaded copy has
  no server at all.

### Hide the GitHub banner

The page shows a small banner with a link back to this repository. To hide it, do one of
these:

- Click the **✕** on the banner. It stays hidden in that browser.
- In your downloaded copy, open `index.html` in a text editor, find
  `const SHOW_BANNER = true;` near the top of the script, and change `true` to `false`.

## How to use it

1. Open **Settings** and set up your game:
   - **Attack slots:** the slots you have bought in the shop, and the premium slot.
   - **Progress:** untick the bosses you have not beaten yet. Their attacks are removed from the plans.
   - **Endergy, Metacoin, Speedrun and Absolute:** these options appear when your progress unlocks them in the game.
2. During a run, click each attack as you pick it in the game. Click **Fuse** when you fuse.
3. Follow the **Best route**. It shows what to pick next and what to fuse.
4. Click **✕** on an attack in the pool if the game is not offering it, and click **New run** when you start again.

Some fusions show a tag such as **needs SIZE + CRIT**. The game offers those fusions only
after you pick up those major stats from the map during the run. The page does not track
your major stats, so check that you have them.

## Choose your equipment

Open **Equipment** at the top of the page.

1. Add the items you bought. The lists hold only what the Matter shop sells.
2. Type the name of each item that you find during runs. English and Spanish names work.
   If the game shows higher stats for an item, set its Reality or Hell level.
3. Fill in **Your setup**: your Element slots and the level you usually reach.
4. To find more items, move the **EVENT** and **LOOT** sliders. Each step gives up about 1% of
   the gain for each +1% of that stat. At 0, they only break ties.
5. Click **Get suggestions**. You get four sets: highest XP, highest damage, highest
   Matter and highest Endergy.

Good to know:

- The sets use only the items you added.
- Luck raises Matter, up to three times the normal amount. For this, the page assumes ordinary
  enemies at your own level.
- The damage set ignores the EVENT and LOOT sliders. It uses your level and does not count extra
  projectiles.
- The Matter shop sells no items that raise Endergy.
- Slots that cannot raise the gain go to the items that make you strongest in a fight. This does
  not count extra projectiles or lifesteal. Events and loot count only if you move their sliders.

## What it covers

- Damage values and fusion recipes for all base attacks and fusions, from the game's own data.
- Which boss unlocks each attack, including the Land and Sea paths.
- Endergy upgrades: the Fusion Slot, and the Overpowered Attack with the day's boosted fusion.
- Metacoin Balance Alteration (levels 0–2) and the Speedrun mode.
- Absolute bonuses for each slot.
- Slots stay in the same order as in the game.
- Equipment stats, with Reality, Hell and Absolute bonuses and the bonuses between items.

Not covered:

- **Lost Attack.** It offers back attacks that you fused, at random.
- **Bonuses that apply to every attack equally**, such as equipment. They do not change
  which attack plan is best.
- **Real damage per hit.** The page uses the damage % that the game shows. For some attacks
  the real damage per hit is different.

## Report a problem

Open an issue on this repository if something does not match the game, for example
a wrong value or a wrong Overpowered fusion for the day. Include the game version.
