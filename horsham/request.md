## What this adds

Horsham, England: 26,846 buildings across 7 km. For 98% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 19,539 chimneys and 90,000 trees come from the same scan.

St Mary's Church has its own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/horsham`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Horsham](https://raw.githubusercontent.com/maldoteth/opencities/pictures/horsham/sheet.jpg)

## Five landmarks

1. St Mary's Church
2. Horsham Museum
3. The Capitol
4. Swan Walk
5. Warnham Mill

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Colors of the ground | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of St Mary's Church | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/horsham_st_mary.py) | MIT |

## Load speed

| | Horsham | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 90 MB | 137 MB | 250 MB |
| Page memory | 41 MB | 75 MB | 150 MB |
| Data to open | 1.31 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, St Mary's Church, Horsham Museum, Swan Walk and Warnham Mill
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

