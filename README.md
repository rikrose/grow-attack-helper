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

## What it covers

- Damage values and fusion recipes for all base attacks and fusions, from the game's own data.
- Which boss unlocks each attack, including the Land and Sea paths.
- Endergy upgrades: the Fusion Slot, and the Overpowered Attack with the day's boosted fusion.
- Metacoin Balance Alteration (levels 0–2) and the Speedrun mode.
- Absolute bonuses for each slot.
- Slots stay in the same order as in the game.

Not covered:

- **Lost Attack.** It offers back attacks that you fused, at random.
- **Bonuses that apply to every attack equally**, such as equipment. They do not change
  which plan is best.
- **Real damage per hit.** The page uses the damage % that the game shows. For some attacks
  the real damage per hit is different.

## Report a problem

Open an issue on this repository if something does not match the game, for example
a wrong value or a wrong Overpowered fusion for the day. Include the game version.

## Publishing on GitHub Pages (for the maintainer)

The workflow in `.github/workflows/pages.yml` publishes `index.html` to GitHub Pages each
time a change to `index.html` is pushed to `main`. It publishes only that one file.

To set it up the first time:

1. Create an empty **public** repository called `grow-attack-helper` on GitHub, under
   the `rikrose` account. Do not add a README, licence or `.gitignore`, because this
   repository already has them.
2. Push this repository:

   ```sh
   git remote add origin https://github.com/rikrose/grow-attack-helper.git
   git push -u origin main
   ```

3. On GitHub, open the repository, then **Settings → Pages**.
4. Under **Build and deployment → Source**, select **GitHub Actions**.
5. Open the **Actions** tab, select **Deploy to GitHub Pages**, and click **Run workflow**.
   This step is only needed once: the first push ran before Pages was turned on, so that
   run can fail. After this, each push that changes `index.html` publishes again by itself.
6. When the run is green, the site is at https://rikrose.github.io/grow-attack-helper/.
   The link is also shown in **Settings → Pages**.

If the deploy step fails with a message about the `github-pages` environment, open
**Settings → Environments → github-pages** and make sure that `main` is allowed under
**Deployment branches and tags**.

Optional: in the repository's **About** box on its main page, click the gear icon, then
select **Use your GitHub Pages website** to show the site link there.

## Licence

No licence is chosen yet. Until one is added, all rights are reserved.
