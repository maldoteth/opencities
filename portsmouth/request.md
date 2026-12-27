## What this adds

Portsmouth, England: 40,017 buildings across 10 km. For all but a few the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 48,734 chimneys and 90,000 trees come from the same scan.

HMS Victory has its own 3D model, which I made from the scan and openly licensed photos.

Spinnaker Tower is a simple shape: plain sections at the heights measured in the scan.

It only adds `places/gb/portsmouth`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Portsmouth](https://raw.githubusercontent.com/maldoteth/opencities/pictures/portsmouth/sheet.jpg)

## Five landmarks

1. Spinnaker Tower
2. HMS Victory
3. Mary Rose Museum
4. Portsmouth Cathedral
5. Southsea Castle

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Photos of the ground and roof colors | [Hampshire County Council, aerial photography 2013](http://hampshire.geodata.soton.ac.uk/) | OGL-UK-3.0 |
| Colors of the ground beyond the aerial photos | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of HMS Victory | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/portsmouth_victory.py) | MIT |

- Spinnaker Tower: height 170 m, from https://hgp-architects.co.uk/projects/spinnaker-tower/

## Load speed

| | Portsmouth | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 169 MB | 137 MB | 250 MB |
| Page memory | 65 MB | 75 MB | 150 MB |
| Data to open | 2.44 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, Spinnaker Tower, HMS Victory, Mary Rose Museum and Portsmouth Cathedral
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

