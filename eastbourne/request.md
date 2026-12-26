## What this adds

Eastbourne, England: 24,286 buildings across 8 km. For all but a few the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 18,609 chimneys and 90,000 trees come from the same scan.

Beachy Head Lighthouse, Eastbourne Bandstand, Eastbourne Pier and Wish Tower have their own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/eastbourne`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Eastbourne](https://raw.githubusercontent.com/maldoteth/opencities/pictures/eastbourne/sheet.jpg)

## Five landmarks

1. Eastbourne Pier
2. Eastbourne Bandstand
3. Beachy Head Lighthouse
4. The Grand Hotel
5. Wish Tower

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Colors of the ground | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of Eastbourne Pier | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/eastbourne_pier.py) | MIT |
| Shape of Eastbourne Bandstand | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/eastbourne_bandstand.py) | MIT |
| Shape of Wish Tower | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/eastbourne_wish_tower.py) | MIT |
| Shape of Beachy Head Lighthouse | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/eastbourne_beachy_light.py) | MIT |

## Load speed

| | Eastbourne | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 100 MB | 137 MB | 250 MB |
| Page memory | 48 MB | 75 MB | 150 MB |
| Data to open | 1.48 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Eastbourne Pier, Eastbourne Bandstand and Wish Tower
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

