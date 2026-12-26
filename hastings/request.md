## What this adds

Hastings, England: 28,042 buildings across 8 km. For 98% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 18,408 chimneys and 90,000 trees come from the same scan.

Hastings Castle, Hastings Pier, Marine Court and Net Huts have their own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/hastings`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Hastings](https://raw.githubusercontent.com/maldoteth/opencities/pictures/hastings/sheet.jpg)

## Five landmarks

1. Hastings Castle
2. Hastings Pier
3. Net Huts
4. Marine Court
5. White Rock Theatre

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Colors of the ground | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of Hastings Pier | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/hastings_pier.py) | MIT |
| Shape of Marine Court | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/hastings_marine_court.py) | MIT |
| Shape of Hastings Castle | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/hastings_castle.py) | MIT |
| Shape of Net Huts | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/hastings_net_huts.py) | MIT |

## Load speed

| | Hastings | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 89 MB | 137 MB | 250 MB |
| Page memory | 42 MB | 75 MB | 150 MB |
| Data to open | 1.66 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Hastings Castle, Hastings Pier, Net Huts, Marine Court and White Rock Theatre
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

