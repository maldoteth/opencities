## What this adds

Eastbourne's bandstand becomes a simple shape, as you asked for in #328. The building may still be under copyright, so the detailed model and its two files up close are gone, and `buildings/w530970540.json` takes their place with plain blocks at measured heights.

- The place's card and share picture show the new shape, because the opening view looks at it.
- `SOURCES.md` is new. It holds the credits for the laser scan, the ground colors and the three models that stay (the pier, the Wish Tower and Beachy Head Lighthouse).
- The houses get their windows back. Since #101 their wall look `5` means a floodlit wall without windows. #360 has the whole story and does the same for the other three towns.

## Picture

![The opening view, with the bandstand in front](https://raw.githubusercontent.com/maldoteth/opencities/pictures/eastbourne-bandstand/sheet.jpg)

## Sources

- Heights and outline of each block: the [National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme)
- Colors: estimated from openly licensed photos

## Checks

- [x] My branch has the newest `main`, and `npm run check` for Eastbourne, `npm run neighbors` and `npm test` pass. I changed no limit or check to get there
- [x] I looked at it on the running site, from far away and up close
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor
