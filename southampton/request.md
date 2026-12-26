## What this adds

Southampton, England: 41,561 buildings across 10 km. For all but a few the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 15,415 chimneys and 90,000 trees come from the same scan.

Netley Abbey, Southampton Civic Centre and The Bargate have their own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/southampton`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Southampton](https://raw.githubusercontent.com/maldoteth/opencities/pictures/southampton/sheet.jpg)

## Five landmarks

1. Bargate
2. Southampton Civic Centre
3. Tudor House
4. St Michael's Church
5. Mayflower Theatre

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Hampshire County Council, aerial photography 2013](http://hampshire.geodata.soton.ac.uk/) | OGL-UK-3.0 |
| Shape of The Bargate | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/southampton_bargate.py) | MIT |
| Shape of Netley Abbey | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/southampton_netley_abbey.py) | MIT |
| Shape of Southampton Civic Centre | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/southampton_civic_centre.py) | MIT |

## Load speed

| | Southampton | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 152 MB | 137 MB | 250 MB |
| Page memory | 67 MB | 75 MB | 150 MB |
| Data to open | 1.7 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Bargate, Southampton Civic Centre, St Michael's Church and Mayflower Theatre
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

