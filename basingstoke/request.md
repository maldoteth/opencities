## What this adds

Basingstoke, England: 26,085 buildings across 8 km. For 97% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 28,957 chimneys and 90,000 trees come from the same scan.

The Anvil has its own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/basingstoke`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Basingstoke](https://raw.githubusercontent.com/maldoteth/opencities/pictures/basingstoke/sheet.jpg)

## Five landmarks

1. The Anvil
2. Milestones Museum
3. Fanum House
4. Willis Museum
5. St Michael's Church

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Hampshire County Council, aerial photography 2013](http://hampshire.geodata.soton.ac.uk/) | OGL-UK-3.0 |
| Shape of The Anvil | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/basingstoke_anvil.py) | MIT |

## Load speed

| | Basingstoke | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 103 MB | 137 MB | 250 MB |
| Page memory | 46 MB | 75 MB | 150 MB |
| Data to open | 1.22 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, The Anvil, Willis Museum and St Michael's Church
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

