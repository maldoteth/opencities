## What this changes

Since #101, wall look `5` in `scene.json` means a plain wall that is floodlit after dark. Our towns already used `5` for houses and `6` for shops, two numbers that only my own viewer knew and that used to fall back to ordinary walls here. So on the live site the houses in these towns lost their windows, and after dark every one of them glows.

This gives those walls look `4`, ordinary windows, in Aldershot, Andover and Farnborough. Nothing else in the three files changes.

- Eastbourne gets the same fix in #353, because that request already changes its `scene.json`.
- My 20 open requests get it too, as one commit on top of each.
- My own script that prepares a town now does this by itself, so it can't happen again.

## Picture

![Andover before and after, by day and after dark](https://raw.githubusercontent.com/maldoteth/opencities/pictures/windows/sheet.jpg)

## Sources

No new facts or shapes.

## Checks

- [x] My branch has the newest `main`, and `npm run check` for the three towns, `npm run neighbors` and `npm test` pass. I changed no limit or check to get there
- [x] I looked at it on the running site, by day and after dark
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor
