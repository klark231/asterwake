# Resident Evil Requiem (`0400A58024718000`)

**Provisional profile, never run.** Made from the dump's ExeFS alone with `dm/games/profile_guess.py`, then filled in from the two RE Engine Switch 2 profiles it matches: [PRAGMATA](../0400C76024710000/README.md) (same `sdk` build, `820cd7d096aac448693f504400cc2375`, SDK 20.5.15 Ounce) and [Resident Evil 4](../0400569027BF4000/README.md).

| Module | Build ID | What |
|---|---|---|
| `main` | `3501ac0981188ceabf2dcc48cf02e4ca` | the game (RE Engine "via", 128 MB) |
| `sdk` | `820cd7d096aac448693f504400cc2375` | nnSdk 20.5.15 (Ounce) |
| `subsdk0` | `2440dd6fdaaff65f9afb1aa31c593098` | C / libc, not loaded |
| `subsdk1` | `95e1bacb2ad2b6f83b671ba4022c3893` | C / libc, not loaded |

## Shader tables

`shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv`, `pso_pairs.tsv`: 74,427 shaders (compute 10,894, domain 41, geometry 30, hull 35, mesh 1,399, pixel 34,809, vertex 27,219), made with `shader_split.py` from the base game's `re_chunk_000.pak` and its patches 002-006 (RomFS `re_chunk_000.pak.patch_00N.pak`).

## Guessed, check on the first run

- `depth_mode zero`: copied from PRAGMATA / RE4; the host log shows `depth mode: near=...`.
- Memory (`mem_*`, `app_pool`): PRAGMATA's values; the NPDM asks for 40 MB of system resource (PRAGMATA 20 MB), so the alias region may need to grow.
- `romfs_marker re_chunk_000.pak`: the usual RE Engine name; change it if the RomFS's first PAK is named otherwise.
- Version label `v0`: rename in all three `game.tsv` rows if the dump is an update folder.
