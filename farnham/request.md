## What this adds

Farnham, England: 10,992 buildings across 4.6 km. For 95% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 11,595 chimneys and 66,124 trees come from the same scan.

Farnham Castle and Waverley Abbey House have their own 3D model, which I made from the scan and openly licensed photos.

St Thomas on the Bourne is a simple shape: plain sections at the heights measured in the scan.

It only adds `places/gb/farnham`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Farnham](https://raw.githubusercontent.com/maldoteth/opencities/pictures/farnham/sheet.jpg)

## Five landmarks

1. Farnham Castle
2. St Andrew's Church
3. Waverley Abbey House
4. Farnham Pottery
5. St Thomas on the Bourne

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Surrey County Council, Surrey Air Survey](https://wiki.openstreetmap.org/wiki/Surrey_Air_Survey) | ODbL-1.0 |
| Photos of the ground and roof colors | [Hampshire County Council, aerial photography 2013](http://hampshire.geodata.soton.ac.uk/) | OGL-UK-3.0 |
| Shape of Farnham Castle | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/farnham_castle.py) | MIT |
| Shape of Waverley Abbey House | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/farnham_waverley_house.py) | MIT |

## Load speed

| | Farnham | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 53 MB | 137 MB | 250 MB |
| Added up with Aldershot beside it (191 MB alone) | 244 MB | | 250 MB |
| Page memory | 27 MB | 75 MB | 150 MB |
| Data to open | 1.01 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Farnham Castle, St Andrew's Church, Waverley Abbey House and St Thomas on the Bourne
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

