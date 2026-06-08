(needs a better name)
GOALS:
* Can make large multi-layer game maps
* Can fill maps with large amounts of interactive/dynamic elements without using "sprites"
* Dynamic elements can move around on maps, including "smoothly"
* Elements have deterministic behavior each "tick", including predictable ordering/conflict resolution
* [no list of stats- is this actually important? enables more parallelism]
* Designed for future high performance

Map/layer types
* static: directly maps to tile visuals
* dynamic: contains "built-ins" that can move and determine their own visuals

Static: aiming for 32 bits per 8x8 tile
* may allow dynamic bitfields so user can over/under index on charset size, color space, available FX as desired
* [8+] "Character"
* [5-20] Color(s)
* [3] Flip/mirror/rotate/invert/etc.
* Special FX?

Dynamic: aiming for 64-128 bits but much more flexible here
* [8] TypeID (from "library" of "built-ins")
* Parameters (e.g. P1-P3/OBJ1-OBJ6 equivalents)
* Instruction pointer? Cycle?
* [Current character/color]?
* [8] X/Y offset (4 bits each e.g. -7 to 7)
* Velocity?
* [4+] Link to next/prev (for connecting larger objects, chains/snakes, teleporters, etc.)
    * Directional link: 2 bits each allows any size NxN objects, nextlink options are `xSEW` and prevlink `NxEW`
    * Chains: 5+ bits total allows `xNSEW` for both and gives directly-chained snakes
    * Longer distances: [TODO: consider options]

BRAINSTORMING: Dynamic maps run in parallel: (compute shader)
* Each cell has read-only access to all prior state of map (or possibly within a certain range)
* Outputs new cell contents
* Movement: output destination cell? second pass to resolve conflicts?
