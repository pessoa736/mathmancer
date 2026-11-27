# Mathmancer

> **Status: on hold, very incomplete and buggy.** I don't know if or when I'll work on it again. The only thing that works is **walking around**.

A game I first started in **GameMaker** and then moved to Lua when I decided to build my own engine. Today it serves mostly as a **test bed for that engine's API**, not as a game in progress.

## The engine

Mathmancer runs on [PudimBasicsGl](https://github.com/pessoa736/PudimBasicsOpenGL), my Lua wrapper around a C graphics library (OpenGL): window, 2D rendering, textures, input, audio, text and so on. The engine lives in its own repo and was largely vibe-coded with AI; this game is where I try its API out. Vector math comes from [VMSL](https://github.com/pessoa736/VectorAndMatrixSystemLua).

## What's here

- `init.lua`: entry point and main loop
- `src/assets_scripts/`: player (movement and walking animation), game core / screen management, tiled background, small helpers (`lerp`, `clamp`, ...)
- `src/sprites/`: player, enemies, gun, bullet, floor, shadow and the color palette
- `src/constants/`: colors and screen sizes

Enemies, shooting and the gun have sprites but no working gameplay.

## Art

All sprites in `src/sprites/` were drawn by me.

No font is included. The FPS counter is drawn only if you put a `.ttf` file at `src/fonts/font.ttf`; without it the counter is skipped.

## Running

Requires Lua 5.4, LuaRocks and OpenGL 4.6. `run.sh` and `update_modules.sh` call `./lua` and `./luarocks`, the project-local wrappers that `luarocks init` creates; they are not committed, so a fresh clone needs them first:

```bash
luarocks init --lua-version 5.4
./update_modules.sh   # installs pudimbasicsgl and vmsl
./run.sh              # builds the rockspec and starts the game
```

I haven't run these steps on a fresh clone.

## License

MIT. See [LICENSE](LICENSE).
