# game-xr-rowing · 01 / Venezia

[穿过叹息桥](https://shawnq-msft.github.io/game-xr-rowing/venice/) · 48 m WebXR rowing vignette. Desktop: drag to look, Space to row. Quest Browser: enter VR seated, right grip to cruise, left grip to pause, triggers to row. No PC streaming required. Artistic reconstruction, not for navigation.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Derived route and city data in venice/laguna.bin: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Gzip stream: mesh blocks described in rowing.js (kind, vertex count, index count, min xyz, span xyz; packed unsigned 16-bit normalized XYZ, RGB8, unsigned 16/32-bit indices), 112 float32 XZ route pairs, then the shadow map. Little endian. Three.js MIT (venice/THREE-LICENSE.txt). Textures adapted from Poly Haven, CC0:
- https://polyhaven.com/a/grey_plaster_03
- https://polyhaven.com/a/worn_mossy_plasterwall
- https://polyhaven.com/a/worn_plaster_wall
- https://polyhaven.com/a/sandstone_cracks