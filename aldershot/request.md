## What this adds

Aldershot, England: 29,247 buildings across 7 km. For 97% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 18,870 chimneys and 90,000 trees come from the same scan.

Royal Garrison Church of All Saints has its own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/aldershot`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Aldershot](https://raw.githubusercontent.com/maldoteth/opencities/pictures/aldershot/sheet.jpg)

## Five landmarks

1. Royal Garrison Church of All Saints
2. Cathedral of St Michael and St George
3. Aldershot Observatory
4. Prince Consort's Library
5. Princes Hall

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Hampshire County Council, aerial photography 2013](http://hampshire.geodata.soton.ac.uk/) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Surrey County Council, Surrey Air Survey](https://wiki.openstreetmap.org/wiki/Surrey_Air_Survey) | ODbL-1.0 |
| Shape of Royal Garrison Church of All Saints | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/aldershot_garrison_church.py) | MIT |

## Load speed

| | Aldershot | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 191 MB | 137 MB | 250 MB |
| Page memory | 75 MB | 75 MB | 150 MB |
| Data to open | 0.54 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Royal Garrison Church of All Saints, Prince Consort's Library and Princes Hall
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

