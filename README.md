# game-xr-rowing · 01 / Venezia

[穿过叹息桥](https://shawnq-msft.github.io/game-xr-rowing/venice/) · 48 m WebXR rowing vignette. Desktop: drag to look, Space to row. Quest Browser: enter VR seated, right grip to cruise, left grip to pause, triggers to row. No PC streaming required. Artistic reconstruction, not for navigation.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Derived route and city data in venice/laguna.bin: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Gzip stream: mesh blocks described in rowing.js (kind, vertex count, index count, min xyz, span xyz; packed unsigned 16-bit normalized XYZ, RGB8, unsigned 16/32-bit indices), 112 float32 XZ route pairs, then the shadow map. Little endian. Three.js MIT (venice/THREE-LICENSE.txt). Textures adapted from Poly Haven, CC0:
- https://polyhaven.com/a/grey_plaster_03
- https://polyhaven.com/a/worn_mossy_plasterwall
- https://polyhaven.com/a/worn_plaster_wall
- https://polyhaven.com/a/sandstone_cracks

## Venice circuit

[连续预览](https://shawnq-msft.github.io/game-xr-rowing/route/?s=0) · 仅第 01 段提交画质验收，其他段为通航预览，并非精模成品。route/canali.bin 沿用上方格式和许可，含 19,884 个点，元数据见 route.js。里程按约 0.5 米采样标记。

- [01 帕利亚桥 → 叹息桥](https://shawnq-msft.github.io/game-xr-rowing/route/?s=1) · 108 m
- [02 卡诺尼卡桥与连桥水巷](https://shawnq-msft.github.io/game-xr-rowing/route/?s=2) · 190 m
- [03 城堡区窄巷](https://shawnq-msft.github.io/game-xr-rowing/route/?s=3) · 280 m
- [04 圣普罗沃洛桥 → 出巷](https://shawnq-msft.github.io/game-xr-rowing/route/?s=4) · 417 m
- [05 圣乔治岛水域](https://shawnq-msft.github.io/game-xr-rowing/route/?s=5) · 763 m
- [06 朱代卡东段](https://shawnq-msft.github.io/game-xr-rowing/route/?s=6) · 1100 m
- [07 朱代卡西段](https://shawnq-msft.github.io/game-xr-rowing/route/?s=7) · 1050 m
- [08 主岛西岸](https://shawnq-msft.github.io/game-xr-rowing/route/?s=8) · 840 m
- [09 大运河入口](https://shawnq-msft.github.io/game-xr-rowing/route/?s=9) · 452 m
- [10 车站与大运河北段](https://shawnq-msft.github.io/game-xr-rowing/route/?s=10) · 1250 m
- [11 里亚托桥](https://shawnq-msft.github.io/game-xr-rowing/route/?s=11) · 939 m
- [12 圣保罗水巷](https://shawnq-msft.github.io/game-xr-rowing/route/?s=12) · 792 m
- [13 学院桥](https://shawnq-msft.github.io/game-xr-rowing/route/?s=13) · 849 m
- [14 安康圣母教堂](https://shawnq-msft.github.io/game-xr-rowing/route/?s=14) · 520 m
- [15 圣马可水面](https://shawnq-msft.github.io/game-xr-rowing/route/?s=15) · 392 m
