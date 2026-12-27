## What this adds

Andover, England: 19,485 buildings across 7 km. For 98% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 16,888 chimneys and 90,000 trees come from the same scan.

The Guildhall has its own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/andover`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Andover](https://raw.githubusercontent.com/maldoteth/opencities/pictures/andover/sheet.jpg)

## Five landmarks

1. Andover Guildhall
2. St Mary's Church
3. Andover Museum
4. The Lights
5. Chantry Centre

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Hampshire County Council, aerial photography 2013](http://hampshire.geodata.soton.ac.uk/) | OGL-UK-3.0 |
| Shape of The Guildhall | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/andover_guildhall.py) | MIT |

## Load speed

| | Andover | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 69 MB | 137 MB | 250 MB |
| Page memory | 36 MB | 75 MB | 150 MB |
| Data to open | 1.08 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Andover Guildhall, St Mary's Church, Andover Museum, The Lights and Chantry Centre
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

