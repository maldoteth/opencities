## What this adds

Winchester, England: 12,676 buildings across 7 km. For 99% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 19,967 chimneys and 90,000 trees come from the same scan.

The Great Hall, Winchester Cathedral and Winchester College Chapel have their own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/winchester`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Winchester](https://raw.githubusercontent.com/maldoteth/opencities/pictures/winchester/sheet.jpg)

## Five landmarks

1. Winchester Cathedral
2. The Great Hall
3. Winchester College Chapel
4. Hospital of St Cross
5. City Mill

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Hampshire County Council, aerial photography 2013](https://wiki.openstreetmap.org/wiki/Hampshire) | OGL-UK-3.0 |
| Shape of Winchester Cathedral | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/winchester_cathedral.py) | MIT |
| Shape of The Great Hall | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/winchester_great_hall.py) | MIT |
| Shape of Winchester College Chapel | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/winchester_college_chapel.py) | MIT |

## Load speed

| | Winchester | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 85 MB | 137 MB | 250 MB |
| Page memory | 48 MB | 75 MB | 150 MB |
| Data to open | 0.94 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Winchester Cathedral, The Great Hall, Winchester College Chapel and City Mill
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

