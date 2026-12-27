## What this adds

Fareham, England: 15,262 buildings across 5.3 km. For 99% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 13,220 chimneys and 77,379 trees come from the same scan.

Cams Hall has its own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/fareham`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Fareham](https://raw.githubusercontent.com/maldoteth/opencities/pictures/fareham/sheet.jpg)

## Five landmarks

1. Holy Trinity Church
2. Cams Hall
3. Cams Mill
4. St Peter and St Paul's Church
5. Civic Tower

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Hampshire County Council, aerial photography 2013](http://hampshire.geodata.soton.ac.uk/) | OGL-UK-3.0 |
| Shape of Cams Hall | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/fareham_cams_hall.py) | MIT |

## Load speed

| | Fareham | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 64 MB | 137 MB | 250 MB |
| Added up with Portsmouth beside it (169 MB alone) | 233 MB | | 250 MB |
| Page memory | 31 MB | 75 MB | 150 MB |
| Data to open | 0.39 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Cams Hall, Cams Mill, St Peter and St Paul's Church and Civic Tower
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

