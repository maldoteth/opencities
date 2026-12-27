## What this adds

Brighton, England: 41,997 buildings across 10 km. For all but a few the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 16,396 chimneys and 90,000 trees come from the same scan.

Brighton Palace Pier and Royal Pavilion have their own 3D model, which I made from the scan and openly licensed photos.

Brighton i360 is a simple shape: plain sections at the heights measured in the scan.

It only adds `places/gb/brighton`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Brighton](https://raw.githubusercontent.com/maldoteth/opencities/pictures/brighton/sheet.jpg)

## Five landmarks

1. Royal Pavilion
2. Brighton i360
3. Brighton Palace Pier
4. Brighton Dome
5. St Bartholomew's Church

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Shape of Royal Pavilion | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/brighton_pavilion.py) | MIT |
| Shape of Brighton Palace Pier | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/brighton_palace_pier.py) | MIT |
| Colors of the ground | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |

- Brighton i360: height 162 m, from https://en.wikipedia.org/wiki/Brighton_i360

## Load speed

| | Brighton | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 189 MB | 137 MB | 250 MB |
| Page memory | 83 MB | 75 MB | 150 MB |
| Data to open | 2.28 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Royal Pavilion, Brighton Palace Pier, Brighton Dome and St Bartholomew's Church
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

