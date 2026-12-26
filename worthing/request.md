## What this adds

Worthing, England: 29,681 buildings across 8 km. For 99% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 18,709 chimneys and 89,579 trees come from the same scan.

Dome Cinema, Pavilion Theatre and Worthing Pier have their own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/worthing`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Worthing](https://raw.githubusercontent.com/maldoteth/opencities/pictures/worthing/sheet.jpg)

## Five landmarks

1. Worthing Pier
2. Dome Cinema
3. Connaught Theatre
4. Worthing Museum
5. Worthing Town Hall

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Colors of the ground | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of Worthing Pier | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/worthing_pier.py) | MIT |
| Shape of Dome Cinema | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/worthing_dome.py) | MIT |
| Shape of Pavilion Theatre | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/worthing_pavilion.py) | MIT |

## Load speed

| | Worthing | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 109 MB | 137 MB | 250 MB |
| Page memory | 47 MB | 75 MB | 150 MB |
| Data to open | 1.5 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Worthing Pier, Dome Cinema, Connaught Theatre, Worthing Museum and Worthing Town Hall
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

