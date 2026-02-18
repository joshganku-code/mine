# Mini Block World

A tiny browser game inspired by Minecraft-style block building.

## Play locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Controls

- Move: `A/D` or arrow keys
- Jump: `W`, `Space`, or `↑`
- Break block: left click (within reach)
- Place block: right click (within reach)
- Select block to place: `1` dirt, `2` stone, `3` wood

## How well you're playing

The game now shows a live **Rating** and **Score** in the HUD:

- **Mined** blocks increase score.
- **Placed** blocks increase score more (encourages building).
- **Falls** reduce score.

Rating tiers:

- `Newcomer` (< 20)
- `Crafter` (20-59)
- `Builder` (60-119)
- `Miner Pro` (120-219)
- `Block Master` (220+)

Tip: farm stone/wood, then build upward platforms without falling to quickly raise your rating.
