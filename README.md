# wr-land-data

Prebuilt GSHHG h-tier (high resolution, ~7 km) land edge index files for [signalk-weather-routing](https://github.com/kristianwiklund/signalk-weather-routing).

## Contents

| File | Size | Description |
|---|---|---|
| `data/edge-index.bin.gz` | 22 MB | Land edge index — 144,749 GSHHG h-tier L1 polygons |
| `data/dilated-edge-index.bin.gz` | 75 MB | Same data dilated by 0.5 NM and union-merged |

## Source data

Built from [GSHHG](https://www.soest.hawaii.edu/pwessel/gshhg/) version 2.3.7, high resolution (`h`) tier.

## License

GSHHG is distributed under the [LGPL](https://www.gnu.org/licenses/lgpl-3.0.html). These derived index files carry the same license.
