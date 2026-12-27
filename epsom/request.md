## What this adds

Epsom, England: 32,725 buildings across 7 km. For all but a few the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 19,815 chimneys and 90,000 trees come from the same scan.

Epsom Clock Tower has its own 3D model, which I made from the scan and openly licensed photos.

Epsom Downs Racecourse is a simple shape: plain sections at the heights measured in the scan.

It only adds `places/gb/epsom`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Epsom](https://raw.githubusercontent.com/maldoteth/opencities/pictures/epsom/sheet.jpg)

## Five landmarks

1. Epsom Downs Racecourse
2. Epsom Clock Tower
3. St Martin of Tours
4. Nonsuch Mansion
5. The Horton

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Surrey County Council, Surrey Air Survey](https://wiki.openstreetmap.org/wiki/Surrey_Air_Survey) | ODbL-1.0 |
| Colors of the ground beyond the aerial photos | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of Epsom Clock Tower | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/epsom_clock_tower.py) | MIT |

## Load speed

| | Epsom | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 114 MB | 137 MB | 250 MB |
| Page memory | 42 MB | 75 MB | 150 MB |
| Data to open | 1.28 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Epsom Clock Tower and St Martin of Tours
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

