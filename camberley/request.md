## What this adds

Camberley, England: 24,211 buildings across 7 km. For all but a few the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 18,833 chimneys and 90,000 trees come from the same scan.

Old College, Sandhurst and St Michael's Church have their own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/camberley`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Camberley](https://raw.githubusercontent.com/maldoteth/opencities/pictures/camberley/sheet.jpg)

## Five landmarks

1. Old College, Sandhurst
2. Staff College
3. New College, Sandhurst
4. St Michael's Church
5. Camberley Theatre

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Surrey County Council, Surrey Air Survey](https://wiki.openstreetmap.org/wiki/Surrey_Air_Survey) | ODbL-1.0 |
| Photos of the ground and roof colors | [Hampshire County Council, aerial photography 2013](http://hampshire.geodata.soton.ac.uk/) | OGL-UK-3.0 |
| Colors of the ground beyond the aerial photos | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of Old College, Sandhurst | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/camberley_old_college.py) | MIT |
| Shape of St Michael's Church | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/camberley_st_michael.py) | MIT |

## Load speed

| | Camberley | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 114 MB | 137 MB | 250 MB |
| Page memory | 50 MB | 75 MB | 150 MB |
| Data to open | 0.81 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Old College, Sandhurst, New College, Sandhurst and St Michael's Church
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

