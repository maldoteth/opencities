## What this adds

Crawley, England: 34,441 buildings across 9 km. For 99% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 18,106 chimneys and 90,000 trees come from the same scan.

St Nicholas' Church, Worth has its own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/crawley`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Crawley](https://raw.githubusercontent.com/maldoteth/opencities/pictures/crawley/sheet.jpg)

## Five landmarks

1. St Nicholas' Church, Worth
2. The Hawth
3. The Beehive
4. Ifield Water Mill
5. County Mall

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Colors of the ground | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of St Nicholas' Church, Worth | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/crawley_worth_church.py) | MIT |

## Load speed

| | Crawley | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 119 MB | 137 MB | 250 MB |
| Page memory | 54 MB | 75 MB | 150 MB |
| Data to open | 1.24 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, St Nicholas' Church, Worth and The Beehive
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

