# GPU

Designed around 8x8 pixel tiles as a building block

Primary target platform resolutions:
- Steamdeck: 1280x800
- Switch: 1280x720
- FullHD: 1920x1080 (Steam 54%)
- WQHD: 2560x1440 (Steam 20%)

To avoid non-integer zoom, we have two main possible resolutions:
- 424x240 = 53x30 tiles ("LoRes" mode)
    - Steamdeck: Scale x3, plus 8 / 80 pixels horiz / vert
    - Switch: Scale x3, plus 8 / 0
    - FullHD: Scale x4, plus 224 / 120
        - Alt: Scale x4.5, plus 12 / 0
    - WQHD: Scale x6, plus 16 / 0
- 640x360 = 80x45 tiles ("HiRes" mode)
    - Steamdeck: Scale x2, plus 0 / 80
    - Switch: Scale x2
    - FullHD: Scale x3
    - WQHD: Scale x4