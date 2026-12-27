## What this adds

Chichester, England: 11,517 buildings across 6 km. For 92% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 13,551 chimneys and 84,088 trees come from the same scan.

Chichester Cathedral and Market Cross have their own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/chichester`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Chichester](https://raw.githubusercontent.com/maldoteth/opencities/pictures/chichester/sheet.jpg)

## Five landmarks

1. Chichester Cathedral
2. Market Cross
3. Chichester Festival Theatre
4. Pallant House Gallery
5. The Novium

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Shape of Chichester Cathedral | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/chichester_cathedral.py) | MIT |
| Colors of the ground | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of Market Cross | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/chichester_cross.py) | MIT |

- Chichester Cathedral: height 82 m, from https://gilbertscott.org/buildings/chichester-cathedral

## Load speed

| | Chichester | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 67 MB | 137 MB | 250 MB |
| Page memory | 37 MB | 75 MB | 150 MB |
| Data to open | 0.95 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Chichester Cathedral, Market Cross, Chichester Festival Theatre, Pallant House Gallery and The Novium
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

