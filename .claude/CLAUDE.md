# vkchronicle: the live site, vkchronicle.com

A Jekyll site on GitHub Pages. **Pushing to `main` publishes it.** Most posts and data are written by a robot in a second repo, `vknewsblog`, in the folder next to this one.

## Before you start

1. Run `git pull --ff-only`. The robot commits here several times a day, so being behind is normal.
2. If it refuses, stop and tell the user. Don't force-push, reset or discard anything: the robot's posts may exist only on GitHub.
3. Pull again just before you push.

## What the robot owns

Hand edits to these get overwritten. To change them for good, change the script in `../vknewsblog`.

- `_data/popular_posts.yml`, `birthdays.yml`, `upcoming.json`, `this_week.json`
- The releases and tour dates pages

It also adds new files to `_posts` and `_setlists`, and some of its scripts rewrite `_bands` profiles when run. Fixing one of those files by hand is fine. If the same mistake keeps appearing, fix the script instead.

## Rules

- Layouts, includes, styles and hand-written pages are changed here.
- If you change front matter fields or the shape of a `_data` file, check the scripts in `../vknewsblog` that write them, and change both together.
- New posts need body text and an image no other post uses. A check (`scripts/check_posts.py`) moves ones that fail into `_drafts`.
- Don't run scripts in `../vknewsblog` without asking the user. They publish here.
- Keep notes like this one inside `.claude/`. A Markdown file anywhere else can end up on the public site. This repo is public too, so never commit secrets.
