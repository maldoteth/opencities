## What this adds

Bognor Regis, England: 20,570 buildings across 7 km. For 96% of them the height and roof shape come from the Environment Agency's national laser scan, and the rest are estimated. The ground, 20,040 chimneys and 60,966 trees come from the same scan.

Royal Norfolk Hotel has its own 3D model, which I made from the scan and openly licensed photos.

It only adds `places/gb/bognor-regis`. Nothing outside that folder changes. The card picture is from my own copy of the viewer.

## Picture

![Bognor Regis](https://raw.githubusercontent.com/maldoteth/opencities/pictures/bognor-regis/sheet.jpg)

## Five landmarks

1. The Royal Norfolk Hotel
2. Picturedrome Cinema
3. Hotham Park House
4. Regis Centre
5. Bognor Regis Town Hall

## Sources

| What | From | License |
| --- | --- | --- |
| Buildings, streets, water, parks | [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ODbL-1.0 |
| Heights of the ground, roofs, chimneys and trees | [Environment Agency, National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | OGL-UK-3.0 |
| Colors of the ground | [Copernicus Sentinel-2](https://dataspace.copernicus.eu) | Copernicus Sentinel data terms |
| Shape of Royal Norfolk Hotel | [My own model](https://github.com/maldoteth/world-walk/blob/main/tools/england/bognor_norfolk_hotel.py) | MIT |

## Load speed

| | Bognor Regis | London | Limit |
| --- | --- | --- | --- |
| Shapes in graphics memory | 70 MB | 137 MB | 250 MB |
| Page memory | 35 MB | 75 MB | 150 MB |
| Data to open | 0.89 MB | 1.86 MB | 2.5 MB |

`DESKTOP=1 npm run speed`, one after the other on the same computer. It has no graphics card, so its times say nothing and I left them out.

## Checks

- [x] The branch has the newest `main`, and `npm run check`, `npm run neighbors` and `npm test` pass. No limit or check changed
- [x] I looked at it on the running site: the opening view, The Royal Norfolk Hotel, Picturedrome Cinema, Regis Centre and Bognor Regis Town Hall
- [x] Nothing was copied or traced from Google, Apple, Bing, Yelp or Tripadvisor

