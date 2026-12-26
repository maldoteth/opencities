## What this adds

Lewes, England: 7,095 buildings across 6 km. For 97% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 7,591 chimneys and 60,293 trees come from the same scan.

Barbican Gate and Lewes Castle have their own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/lewes`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Lewes](https://raw.githubusercontent.com/maldoteth/opencities/pictures/lewes/sheet.jpg)

## Five landmarks

1. Lewes Castle
2. Anne of Cleves House
3. Harvey's Brewery
4. Southover Grange
5. Barbican House Museum

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Colors of the ground | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of Lewes Castle | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/lewes_castle.py) | MIT |
| Shape of Barbican Gate | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/lewes_barbican.py) | MIT |

## Load speed

| | Lewes | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 36 MB | 137 MB | 250 MB |
| Page memory | 26 MB | 75 MB | 150 MB |
| Data to open | 0.59 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Lewes Castle, Anne of Cleves House, Southover Grange and Barbican House Museum
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

