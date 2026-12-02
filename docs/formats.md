# File format notes

Parsing lives in [wow-alchemy](https://github.com/davidrios/wow-alchemy) (see `decisions/0002-rust-parsers.md`) and is reached through its C ABI (`wa_*` functions), wrapped in `src/WowVR.Formats`. These notes cover what this project needs to know when using each format and packet with the 3.3.5a (12340) client and an AzerothCore server. Numbers are little-endian unless said.

## MPQ

`ClientArchives` sets the load order, and later archives override earlier ones:

1. `Data/`: `common`, `common-2`, `expansion`, `lichking`
2. `Data/<locale>/`: `locale`, `speech`, `expansion-locale`, `lichking-locale`, `expansion-speech`, `lichking-speech`
3. `Data/`: `patch`, then `patch-*` in name order
4. `Data/<locale>/`: `patch-<locale>`, then `patch-<locale>-*` in name order

The locale folder is the one holding `locale-<name>.MPQ`. Archive names are matched without regard to case.

- `base-<locale>.MPQ` and `backup-<locale>.MPQ` are left out on purpose. They aren't game data archives in this order.
- Paths ignore case and treat `/` and `\` alike, but listed names keep whatever case the archive has.
- A patch can delete a file with a marker entry (block flag `0x02000000`, size 0), as `patch-enUS.MPQ` does for `DBFilesClient\CharVariations.dbc`. The chain treats the file as gone from then on, as StormLib does, and doesn't list it. Read as plain files, 5,122 such names would come back as 0 bytes.
- Opening every archive takes a few seconds, so open one chain and share it. Reads share a read-write lock in the FFI, so threads read at once; only adding archives takes it alone.

## BLP

`BlpDecoder` wraps four ways in:

- `ReadInfo` (`wa_blp_info`) reads how a texture is stored without decoding it: version, encoding (JPEG, palette, DXT, BGRA), DXT kind, alpha bits and mipmap count.
- `ConvertToGpu` (`wa_blp_to_gpu`) gives the file's own DXT chain when it's DXT1 without alpha, DXT3 or DXT5, power-of-two sized and every level is whole. Anything else, including DXT1 with 1-bit alpha (GPU DXT1 may ignore it) and DXT files without a whole chain such as `Interface\Icons\INV_Misc_QuestionMark.blp`, comes back as RGBA8 level 0 for the caller to build mipmaps from. It isn't a guide to how a file is stored; use `ReadInfo` for that.
- `Decode` gives RGBA8 for one mipmap level.
- `ConvertToBc1` (`wa_blp_to_bc1`) gives a whole square BC1 chain for terrain, and `ConvertRgbaToBc1` the same from RGBA pixels, for PNG replacements.

Gotchas:

- A DXT mipmap holds `ceil(w/4) * ceil(h/4)` blocks. Sizing it as `ceil(w*h/16)` cuts the small levels of non-square textures short, as `Creature\PHOENIX\RIBBON_TEST.BLP`'s. 866 files store fewer bytes than a level needs; decoding such a level is an error.
- The alpha type byte only picks a DXT kind. An uncompressed BLP2 can have alpha type 2 and alpha depth 136, as `textures\SunGlare.blp` does; its pixels hold their own alpha, so neither matters. `textures\TaxiMaps\TaxiMap00.blp` is palettized with type 4, and loads.
- Palettized BLPs, which character skins and item pieces mostly are, keep their 256 palette entries as blue, green, red and a padding byte. 1- and 4-bit alpha must be scaled up to 8 bits.
- **BC1 for terrain:** a BC2 or BC3 block holds 8 bytes of alpha, then a color block that always has 4 colors. Terrain ignores alpha, so the color block alone makes a BC1 block with no quality loss. BC1 only reads a block as 4 colors when its first endpoint is the larger; otherwise the endpoints swap, and the indexes swap 0 with 1 and 2 with 3 (`xor 0x55555555`). Equal endpoints become one solid color. Textures that are smaller than the size asked for, non-square, not DXT, or missing mipmaps are decoded, resized and encoded again, which loses quality and takes longer.

## WDT

- `MAIN` gives which of the 64x64 tiles exist. Tile X runs east and tile Y runs south, and ADT files are named `<map>_<x>_<y>.adt`. A tile is 533.33 yards, and tile (0, 0)'s north-west corner is at WoW X and Y of 17,066.67.
- MPHD flags `0x4` and `0x80` both mean big alpha maps, as in wow.export. Azeroth uses neither.
- A map without tiles, as most instances are (the Stockade is `StormwindJail`), names one WMO in `MWMO` and places it in `MODF` (`wa_wdt_global_wmo`). Unlike a tile's placements, its position counts from the map's middle, not its north-west corner: the Stockade's is all zeros, and its WMO's own coordinates are the world's. Some instances have terrain instead (`DeadminesInstance` has 36 tiles).

## ADT

Reached through `wa_adt_open`, which gives `AdtTerrain`. `TerrainMeshData` turns it into one mesh per tile. wow-alchemy-adt reads and writes back every ADT of the client byte for byte.

- **Chunk position:** the file stores north, west, base height, which `McnkHeader.position` keeps as stored.
- **Vertices:** 145 per chunk, in alternating rows of 9 outer and 8 inner. Columns run east and rows run south.
- **Normals:** signed bytes stored as WoW X, Y, Z. A test against the slope of the heights scored 0.989 for this and at most 0.71 for the others, and WoWModelViewer's `(-b1, b2, -b0)` is the same mapping. wow.export names the bytes x, z, y.
- **Holes:** the low 16 bits are a 4x4 mask, so each bit covers 2x2 cells. High-resolution holes came after this client.
- **Subchunk sizes lie:** MCAL's own size is often wrong (0 in about 210,000 chunks of the client, too large or small in 100,000 more), as WoWModelViewer warns. The MCNK header's size, which includes the 8-byte subchunk header, is the real one. Likewise MCLQ's own size is always 0, and MCNR has 13 bytes of padding its size doesn't count.
- **Alpha maps:** `McnkChunk::alpha_map` decodes a layer's map to 4096 bytes. Compressed layers (MCLY flag) are run-length coded: a command byte's low 7 bits are a count, and with the high bit set the next byte repeats, otherwise that many literal bytes follow. With big alpha, uncompressed maps are 8-bit; otherwise they're 4-bit, low nibble first, scaled by 17.
- **Alpha map edges:** without MCNK flag `0x8000`, a 4-bit map is treated as 63x63, so its last row and column repeat their neighbours. WoWModelViewer differs: it always repeats the row, including for big alpha maps, ignores the flag, and its column fix never runs because it tests the wrong loop variable. wow.export does neither. This hasn't been checked against the wiki or Noggit, so it's worth checking if chunk seams look wrong.
- **Reflection layers:** MCLY flag `0x400` marks a layer whose texture isn't a surface. All 968 flagged layers are in Northrend: 603 `TCB_*` cube maps, always as the base layer, and 365 `tgatest.blp` placeholders. Drawn as ground, they make chunk-sized squares of the wrong color, so `TerrainMeshData.SurfaceTexture` draws the next surface layer instead. The reflection itself isn't rendered.
- **Vertex colors:** `MCCV` tints the ground as `2 * color`. F4 swaps BGRA and RGBA to compare.
- **Ground effects:** each MCLY layer has an effect id, a `GroundEffectTexture` row. A cell takes the effect of the layer showing most at its middle. The 8 bytes of the MCNK header named `no_effect_doodad` are a bit per cell (row by row, assumed) to leave clear. See Ground cover under DBC.

## Rendering terrain

- One draw call per tile: a BC1 `Texture2DArray` of the textures the tile draws, a 1024x1024 alpha atlas (64x64 per chunk), and each chunk's 4 texture indexes in `CUSTOM0`.
- A texture array needs one size, so each tile uses the size of its largest texture, up to 1024. Larger textures use their own smaller mipmaps. BC1 isn't available on mobile GPUs.
- Atlas coordinates stay half a texel inside each 64x64 cell, because neighbouring chunks can use different textures in the same channel.
- Textures repeat 8 times per chunk.
- **Big alpha maps are weights.** In Northrend, neighbouring chunks stack the same textures in different orders, yet each texture's alpha matches across the shared edge and the alphas sum to about 1. So the base layer gets `1 - sum`, and layer order doesn't matter. Painting layers in order gives a visible seam. Older maps can sum past 2 and are still painted in order, as WoWModelViewer's shaders do. The switch is keyed on the WDT's big alpha flag, which is an inference from this data and not something a reference states.
- **Specular:** a terrain texture can have a file beside it named `<name>_s.blp`, with the same colors and its shininess in alpha, where the plain file's alpha is solid. About 45% of `TILESET` is these files. How the client shades them hasn't been compared. `terrain.gdshader` follows acazuc's client: Phong with power 10, the texture's color times the mask, times 2, and none in shadow. WoWModelViewer's reading of later clients is `(N.H)^20` times the mask instead, which is the one to try if this looks wrong. A layer without a `_s` file doesn't shine, where acazuc's falls back to the plain file.

## Liquids

`AdtTerrain.Liquids` comes from `MH2O`, or a chunk's `MCLQ` where `MH2O` has nothing for it, through `wa_adt_liquid`, and `WmoGroup.Liquid` from `MLIQ` through `wa_wmo_group_liquid`. Both arrive as layers on a chunk's 9x9 vertex grid. `LiquidSurface` turns either into mesh data. See `decisions/0006-liquids-sky-zones.md`.

- **Grid:** columns run east and rows run south, like terrain. A test finds water above its lakebed at Crystal Lake only with this order. Cell bit `row * 8 + column` says a cell has liquid.
- **MH2O:** 256 chunk headers of 12 bytes, and offsets count from the start of the chunk's data. Instances are 24 bytes, each a layer covering a `width` by `height` area at an offset in the chunk. Exists bits run through that area with no padding between rows; an offset of 0 means every cell.
- **Vertex formats:** 0 is heights and depths, 1 heights and texture coordinates, 2 depths, 3 all three, each as whole arrays for `(width + 1) * (height + 1)` vertices. With no vertex data, or format 2, the layer sits flat at its minimum height, as in Noggit. The wiki says format 2 is always at height 0, which isn't checked.
- **Heights** can be garbage (even NaN) on vertices no cell uses, so they're limited to the layer's stated range, as Noggit does.
- **MCLQ, the older liquid:** 636 tiles have water only in each chunk's `MCLQ` and none in `MH2O`, 386 of them in Outland (`Expansion01`), and also Valgarde70, Sunwell and several instances. No chunk of the client has liquid in both. `Adt::liquid_layers` turns a chunk's MCLQ layers into the same layers as MH2O's when MH2O has none for that chunk, as AzerothCore's map extractor reads them:
  - There is one 804-byte layer per liquid flag set on the chunk (`0x4` river, `0x8` ocean, `0x10` magma, `0x20` slime), in that order, drawn as LiquidType rows 1 to 4. Only 16 chunks have two layers.
  - A cell has liquid unless its tile byte's low 4 bits are `0xF`; in the client it's always exactly `0x0F`. The low bits otherwise repeat the type (`4` river, `1` ocean, `6` magma, and always agree with the chunk's flags), and the high bits are `0x40` and `0x80` (TrinityCore takes `0x80` for dark water).
  - Water vertices hold a depth byte first; magma's hold texture coordinates, so its depths read as full. Heights are absolute, and all those on cells with liquid lie inside the layer's stated range.
  - The grid's order is the same as MH2O's: on Zangarmarsh's shores, cells with water have ground below the surface 86% of the time in this order, 52% swapped.
- **MLIQ** is a 30-byte header (vertex and cell counts, the corner in the WMO's space, a material), 8 bytes per vertex with the height last, then a byte per cell, where a low nibble of `0xF` means no liquid. It can have no cells at all, and then has nothing past the header. WMO liquid has no depths.
- **Liquid type in WMOs:** with root flag `0x4` the group's liquid field is a LiquidType row. Otherwise it's that field plus 1, or the first wet cell's kind plus 1 when the field says none. Values below 21 name a kind rather than a row: `(v - 1) & 3` gives 13 water (14, ocean, with group flag `0x80000`), 14 ocean, 19 magma and 20 slime, as the client and AzerothCore's extractor do (`WmoLiquid::liquid_type`).
- **WMO liquid height:** a group's surface only counts where the point is inside the group's bounds (raised a little for a swimmer's head) and not far below. Undercity has slime pools 116 yards above some canals.
- **LiquidType.dbc:** field 3 is the kind (0 water, 1 ocean, 2 magma, 3 slime), 14 the shader and 15 the texture pattern, with `%d` for the frame. Shader 3 is procedural, so it draws `XTextures\river\lake_a.%d.blp` instead, as Noggit does.
- **Made, not read:** the underwater view, its fog, the swell, foam and the swimming numbers aren't in the client's data and are by eye. The swell rises and falls by up to about 0.2 yards and fades only at the waterline, because most lakes' depth values are low (median about 0.15). Foam compares the water's height with the scene's depth behind it. The sounds are the client's `Sound\Ambience\UndwaterLoop.wav` (spelled that way) and `EnterWaterMediumA.wav`; nothing here says when the client plays them.

## Sky and light

`LightTable` reads `Light`, `LightParams`, `LightIntBand` and `LightFloatBand`.

- **Light positions** are stored 36 times larger than yards, as east, up and south from the map's north-west corner. All of `0,0,0` means the map's global light. A map with no lights borrows the first global light, as Noggit does. Smaller lights blend in around their positions, each taking its share of what's left.
- **Bands:** a params row owns 18 `LightIntBand` rows from `id * 18 - 17` and 6 `LightFloatBand` rows from `id * 6 - 5`, each up to 16 keys. `SkyBand` names the int bands. Float band 0 is fog distance, times 36, and band 1 is the fraction of it where fog starts.
- **Colors** are `0xRRGGBB`, and times are half minutes since midnight (2880 a day). Curves wrap around midnight.
- **Direct light isn't usable whole.** Elwynn's noon is `(255, 136, 0)`, which adds to a blue ambient to give warm white. Its midnight is a strong blue.
- **Duskwood** differs from Elwynn mainly in fog, at 181 yards against 500.
- **The sun's path** isn't in the files. The tables brighten around 5:30 and darken around 20:30, so the sun rises and sets then.

### Clouds

**Clouds are made, not read.** `SkyClouds` follows the client: 3D value noise of 4 octaves, each twice the frequency and half the strength, with cosine fading and time as the third axis, so clouds change shape without drifting. Time moves 2 noise units a second, with 256 to a lattice cell. `thickness = noise * 64 + 128 - (1 - glow) * 255` and `alpha = 255 * (1 - 0.96^thickness)`. Glow is `LightParams`' fifth column, which is 0.65 on Azeroth's global light, 0.5 on Kalimdor's, 0.25 on Outland's and 0 on Northrend's. The lattice's values and order are random, as in the client, though its order is a fixed table there, so the same shapes don't appear. The client makes textures of 128 to 1024, by its `SkyCloudLOD` setting. This uses 256. Cloud cover is scaled down from the tables by `CloudAmount` in `SkyController`, to taste.

Color is `shaded * ((255 - alpha) / 2 + 64) / 255 + ambient + sunlit * max(N.L, 0)`. N comes from the slope of the first 3 octaves, and the light is a point above the texture, at a height of half its size. It sits where the sun is, or the moon by night, from the middle straight up to the edge at 45 degrees. These are `LightIntBand` rows 10 (sunlit), 11 (shaded) and 12 (ambient). That mapping is an inference: where the client's cloud colors sit in its light data suggests it, and it gives dim blue night clouds where rows 9 to 11 give near-white ones. It hasn't been compared with the real client, and noon may be too warm.

The dome is a sphere's top 45 degrees, with its center below the eye so its edge is on the horizon. Its rings are at 0, 0.025, 0.05, 0.075, 0.1, 0.125, 0.15, 0.175, 0.205, 0.23, 0.245 and 0.25 of pi from the top, and each is 1/11 of the texture's radius out. Clouds show fully to ring 8, at half at ring 9, and not at all from ring 10. They blend in gamma space. The client swaps textures when noise time moves, where this fades between frames every 4 seconds.

### Skyboxes and stars

**Skyboxes** are `LightSkybox` rows, named by `LightParams`' third column, as `.mdx` paths to `.m2` files. A model's animation follows the time of day with flag 1, and flag 2 keeps the made sky, sun, moon, stars and clouds behind it, which otherwise hide once its weight passes 0.99. Models are centered on the eye, unlit, and fade with their light's weight. Their batches all blend and must draw in batch order, so each takes its own render priority: Hellfire's planets sit among nebulae and a lower-dome fog curtain, and in any other order they flicker or show through. Azeroth and Kalimdor's lights use none, and Outland and Northrend's local lights do.

Stars are the model `Environments\Stars\Stars.m2`, a textured half sphere. They show fully until 3:00, fade out by 4:30, and fade back in from 22:30 to midnight, whatever the sun is doing. The client draws them before the sun, moon and clouds. Here they draw after the sky but fade where the moon and clouds cover them.

## Zone sound

- **AreaTable:** field 7 is the `SoundAmbience` row and 8 the `ZoneMusic` row. Subzones often leave them at 0 and use their parent's (field 2).
- **ZoneMusic:** fields 2 and 3 are the shortest silences for day and night, 4 and 5 the longest, and 6 and 7 the sounds.
- **SoundAmbience:** 1 day, 2 night.
- **SoundEntries:** fields 3 to 12 are file names, 13 to 22 their weights, 23 the directory, 24 the volume, 26 the distance of full volume and 27 the cutoff, in yards. A few directories start or end with a backslash, which must be trimmed before joining.
- Music is MP3 and ambience is WAV.

## M2

Reached through `wa_m2_open` with the model and its `<name>00.skin`, which gives `M2Model`.

- **Paths:** placements, DBCs and skyboxes often say `.mdx` (or `.mdl`), from before the format was renamed. The file is `.m2`.
- **Axes:** vertices are X forward, Y left, Z up. `WowCoords.ModelToGodot` gives `(x, z, -y)`, as WoWModelViewer does. Model forward is +X in Godot's axes, the left -Z.
- **Winding:** the files wind the other way from Godot, so `MeshReader` reverses each triangle.
- **Collision:** `bounding_vertices` and `bounding_triangles` are a separate simplified mesh, in the same axes as the model. Models without one, such as grass and most bushes, are walked through.
- **Submeshes:** `level` holds the high bits of `triangle_start`, for models too big for 16 bits.
- **Empty files:** 63 M2s or their skins are empty in this client. `inspect check-models` reports them, and the game skips them.
- **Not drawn:** M2 lights, ribbons, and particle spin, drag and tails.

### Particles

- **Emitters** are 476 bytes on this client. Their "fake" animation blocks hold 2 arrays (times and values), not 3. Reading 3 made 6,365 models fail to parse, because the emitters come last.
- **Rate:** follows WoWModelViewer: `rate / lifespan` per second, which can be well under one per lifespan and differ by emitter, as along a dragon's back.
- **Shape:** type 2 is a sphere of radius `max(length, width) / 2`, and the others a box. The spread applies to plane emitters too, which WoWModelViewer's plain path doesn't do. The horizontal range is a turn around the emitter's axis, often a full circle, so only the vertical range makes the cone.
- **Settings** such as color, size and speed use each one's first key, so ones animated by a sequence don't change.
- **On and off:** emitters switch by their `enabled_in` track, per sequence (or a global sequence's loop), as WoWModelViewer reads it, through `wa_m2_emitter_switches`. A meteor's glow stops at 0.57 s and its fire at 0.8 s of a 3.3-second clip. Reading only the first key kept them on all clip; dropping those that start off lost effects that light later. On a doodad's moving bone, emitters follow the baked bone path.
- **Cells:** `head_cell_animation` flips through the texture's tiles over a particle's life, which is what makes a flame move: `[0, 7, 8, 16]` at `[0, 0.5, 0.5, 1]` plays two runs of frames.
- **Blending:** blend 3 is alpha-keyed, cut below 0.5, and every other mode is drawn additive. WoWModelViewer makes 2 additive too, where the wiki calls it alpha blending. Additive particles use a power of 1.4 rather than a full gamma conversion, by eye, because they add up in gamma space on the client.

## Animated M2s

`M2SkinnedModel` reads bones, sequences, attachments and events. Creatures play clips on a skeleton; doodads bake their stand clip into a bone texture read by the shader. See `decisions/0007-creatures.md`.

- **Bones:** a vertex's bone indexes point straight at the model's bones, not through a lookup table.
- **The bone formula** is `parent * T(pivot) * T(translation) * R * S * T(-pivot)`. In a skeleton, that's a bone at its pivot, with a rest offset of `pivot - parent's pivot`, the translation keys added on, and a bind of `T(-pivot)`.
- **Rotations** are 4 `i16`s, which unpack as `(v < 0 ? v + 32768 : v - 32767) / 32767`. In Godot's axes they're `(x, z, -y, w)`, not reversed. WoWModelViewer writes `(-x, -z, y, w)` because its matrix builder is the inverse of the usual one.
- **Checking the math:** each sequence stores its bounds while playing. Playing human stand gives them to within 0.0004 yards. Reversing the rotations puts every tested clip at least 0.16 off, where correct ones are within 0.125. A count of vertices inside the bounds doesn't show this, as reversed rotations still leave 97% of them inside.
- **Keys** can be outside the M2. Sequence flag `0x20` means they're inside it. Otherwise they're in `<model><id:04>-<variation:02>.anim`, at the same offsets. Flag `0x40` means an alias with no keys, which plays those of `alias_next`.
- **Track headers** are arrays of arrays, with one inner array per sequence. `read_sequence_keys` reads the outer one from the M2 and the inner one from wherever the sequence's keys are. The crate's `M2BoneData` reads both from the M2, which is garbage for external sequences, so don't use it for those.
- **Global sequences** hold their keys in the first slot, and 16,408 of the 165,781 rotation tracks in stand, walk and run use one. None of those tracks is curved.
- **Models:** 1,098 of the 1,104 models that displays use parse, and the other 6 are empty files.
- **Clip ids** (AnimationData): 0 stand, 1 death, 4 walk, 5 run, 6 dead, 11 and 12 shuffle left and right (turning on the spot), 13 walk backwards, 15 hands closed, 34 and 35 an NPC's welcome and goodbye, 37 jump start, 38 jump, 39 jump end, 40 fall, 41 swim idle, 42 swim, 43 and 44 swim left and right, 45 swim backwards, 60 talk, and for game objects 146 open, 147 opened, 148 close, 149 closed. Melee and spell clips are below. There's no strafe clip on land: the body turns towards where it's going, up to a quarter turn (the other way going backwards). AnimationData field 5 is each animation's fallback, followed when a model lacks one (at most 4 steps here).
- **Upper body:** a second clip (a swing, a cast) plays on key bone 4, the lower spine, and everything under it, faded in and out by weight, while the hips and legs keep walking.

### A character's skeleton

`inspect bones <m2>` prints one. Bones have no rest turn, so the pivots are the bind pose, which for characters stands with the arms hanging, the elbows a little bent and the palms toward the thighs.

- **Key bones:** 4 the lower spine and 5 the waist, both under one hips bone (human: 1, key 26), with the legs under the waist; 6 the head, hanging from a bone that holds the neck and the collarbones (2 left, 3 right), the upper arms (0 left, 1 right) under them, then the forearm, then the hand that holds the fingers' first bones (8 to 12 right, 13 to 17 left, index first, the thumb last). The legs have no key bones. Helper bones share a pivot with a real one (human: 35 at the left elbow).
- **Attachments:** 0 shield, 1 right palm, 2 left palm, 5 right shoulder, 6 left shoulder, 11 helm; spell effects use 15 to 25 too (see Spell visuals). The palm attachment's bone hangs below the hand. A held item sits at the attachment's position less its bone's pivot.
- **Closed hands:** a hand with something in it takes its fingers from the first pose of sequence 15, as in WoWModelViewer.

### Events

See `decisions/0009-billboards-and-creature-sounds.md`.

- **Layout:** a 4-byte name, a data value, a bone and a position, followed by a track of times with no values, where each time means "fire now". Their times are per sequence, in the `.anim` file for sequences kept there.
- **What creatures fire** in stand, walk and run, by how many of the 1,098 models: `$BTH` 680, `$RR0` 630, `$RL0` 626, `$FSD` 632, `$FL0` 622, `$FR0` 621, `$HIT` 336, `$CST` 360, `$WNG` 109, `$FD1` 69. Footsteps and wing flaps play creature sounds.

### Billboards

- **Flags** on a bone are `0x8` spherical, then `0x10`, `0x20` and `0x40` to turn around the model's X, Y or Z only. The wiki says only one is ever set. Of the client's M2s, 1,797 use spherical, 376 lock Z, 12 lock X and 12 lock Y.
- **Facing:** the model's X points at the viewer and its Z up, as in WoWModelViewer's `Bone::calcMatrix`, which only does spherical. The wiki adds that locked ones exist, and these turn to face the viewer's position.

## M2 textures and effects

`M2BatchLooks` works out how each batch draws, for doodads and creatures alike. Batches with one still texture keep a plain `StandardMaterial3D`. Others get `godot/shaders/m2_combiners.gdshaderinc`. See `decisions/0008-m2-effects.md`.

- **`shader_id` isn't the shader on this client.** It's nearly always 0 on disk, and the client works the shader out when it loads a skin. `M2ShaderSelection` follows the wiki's port of those functions, on `M2/.skin/WotLK_shader_selection`, which calls itself "mostly-working".
- **Bits of the result:** `0x70` is the first texture's combiner and `0x07` the second's, `0x80` and `0x08` mean they're sphere mapped, `0x4000` means the last one uses the second UV set, and `0x8000` means a special case: `0x8000` alone isn't drawn, and `0x8001` to `0x8003` are `Opaque_Mod2xNA_Alpha`, `Opaque_AddAlpha` and `Opaque_AddAlpha_Alpha`.
- **Layers merge.** A shine in its own batch, with a sphere map and add or mod2x blending, merges into the opaque batch below it when their texture weights match. Drawing both, as WoWModelViewer's 3.3.5a tag does, gives the wrong look. Its upstream code from 2026 reaches the same result for these models.
- **Combiner formulas** are on the wiki's `M2/Rendering`. They're in gamma space, so the shader's samplers aren't `source_color` and it converts at the end.
- **Lookups:** a batch's texture, UV set and transform indexes are the first of `texture_count` in their lookup tables.
- **Texture types:** 0 is the named file; others are chosen at runtime, such as 1 a character's body, 2 a cape, 6 hair, 8 fur, and 11 to 13 a creature's skins (see Creature displays).
- **Material flags:** render flag `0x1` unlit, `0x4` two-sided. M2 blend modes are 0 opaque, 1 alpha key, 2 alpha, 3 and 4 additive, 5 and 6 modulate.
- **Alpha** is color alpha times the first texture weight. A batch whose alpha is always 0 isn't drawn, whatever its blend mode.
- **Blending:** the client blends in gamma space and Godot in linear, which makes faint glows far too strong. Alpha batches raise their alpha to the power of 2.2, and unlit additive ones multiply color by alpha before converting it. Both are exact only over a dark background.
- **Color tracks** replace lighting with a tint. WoWModelViewer draws them this way, through emission, but no reference states what the client does. Opaque batches on creatures are the exception: they multiply the lit color. Human eyelids are such a batch, with a white track, so replacing lighting left them bright against a dark face.
- **Texture transforms** only apply when batch flag `0x10` is clear, as in WoWModelViewer. Rotation is around the texture's middle, as the wiki says, with no real model checked for direction.
- **Time:** tracks on a global sequence loop on its length, and others on the first sequence's. WoWModelViewer also reads color and weights from the first sequence, whatever is playing.
- **Specular:** M2s have none, by WoWModelViewer's reading.
- **Numbers:** of 22,619 non-empty M2s, 10,577 batches use two textures, 8,963 animate and 8,829 are sphere mapped. Every combiner they reach is in the shader. The client's wiki says blend modes 3 and 7 aren't used in 3.3.5.

## WMO

Reached through `wa_wmo_open` and `wa_wmo_group_open`, which use `wow_alchemy_wmo`'s `WmoRoot` and `WmoGroup`. They read every chunk of version 17 files, and every root and group of the client writes back byte for byte.

- **Group files** are `<root>_NNN.wmo`. `MOGP` wraps all the other chunks, after a 68-byte header. The header holds the group's box at byte 12, its `MOPR` range at bytes 36 and 38, and its transition batch count (the first batches) at byte 40.
- **Names:** materials and doodads hold offsets into `MOTX` and `MODN`, which can have gaps, so names must be read by offset. The top byte of a doodad's name offset is flags.
- **Materials:** MOMT's shader is 0 diffuse, 1 specular, 2 metal, 3 environment, 4 opaque, 5 environment metal, and so on. Flag `0x1` unlit, `0x4` two-sided, `0x20` a window. Blend 0 opaque, 1 alpha key, 2 alpha, 3 additive, 4 and 5 modulate.
- **Collision:** a triangle collides if its `MOPY` flags have `0x08`, or if it's drawn: `0x20` without `0x04` (detail), and a material other than `0xFF`. Material `0xFF` with `0x08` is collision only.
- **Indoor or outdoor:** a group is indoor with `MOGP` flag `0x2000` unless it also has `0x40`, which means lit from outside. 88 of Stormwind's 286 groups and 4 of Undercity's 206 have both, and have no vertex colors, so treating them as indoor draws them fully bright at any hour. Flag `0x8` is plain exterior.
- **Doodad sets:** a placement shows set 0 and its own set.
- **Doodads' context:** `MODR` in a group lists the doodads standing in it. As in WoWModelViewer's upstream, one listed by an indoor group is indoor, even if an outdoor group lists it too. Doodads placed on a tile (`MDDF`) are always outdoor.
- **Specular:** exterior materials with shader 1, 2 or 5 follow acazuc's client: Phong with power 10, plain, times alpha times 4, or times the texture color.

### Vertex colors and light

`MOCV` is BGRA, and only indoor groups use it here. WoWModelViewer's upstream found exterior groups' `MOCV` isn't a tint and leaves it out, but the client does draw any group with `MOCV` as `mocv * light`, so this is worth comparing on a group that has it. `WmoVertexLight` does what follows.

- **Fixing on load:** unless `MOHD` flag `0x8` is set, a transition batch's color becomes `c >> 1`, keeping its alpha, and any other becomes `((c * a >> 6) + c) >> 1` with alpha 255. No base color is subtracted: that's in the wiki's code from the later build 18179.
- **Attenuation:** unless `MOHD` flag `0x1` is set, transition vertices then attenuate: opacity adds up `1 - 0.15 * distance` over portals to the outside, drops to 0 within a yard of a portal to another room, the color moves towards 127 by it, and alpha becomes it. Alpha picks the light by group flag `0x8`, not by which batches a vertex is in.
- **The client's programs** are in the MPQs as readable ARB assembly at `shaders\Pixel\arbfp1\` and `shaders\Vertex\arbvp1\` (not `_shaders\`, whose files are empty). Pixel programs are `2 * texture * color`. A vertex program is chosen by `(shadow level * 15 + local lights) * 2 + lit`. Unlit passes the color through. Lit is `saturate(mocv * saturate(c10 + c11 * N.L) + c29)`, or on the unified path, `MOHD` flag `0x2`, `saturate(saturate(c10 + c11 * N.L) * c28 + mocv + c29)`. `c10` is ambient, `c11` directional light, `c12` its direction; `c28` is 0.5, and `c29` is half of the material's emissive plus, when the camera is in that WMO, the world's ambient. A window material uses a softer light: directional is the average of ambient and directional, and ambient is that plus 16/255. Unified interiors have `c10` = `MOHD`'s color and `c11` = 0.
- **Passes:** with `MOCV` on the normal path, interior batches are unlit, exterior batches lit, and a transition batch is drawn twice, lit with blend mode 9 and then unlit with blend mode 7, which mix by alpha. Only the lit pass takes shadows. Without `MOCV`, it draws lit unless material flag `0x1` is set. Blend modes' names are from memory of the wiki's table, and the two passes only make sense as a mix.
- **Here:** the outside's light is added in linear space to match the ground outside, with its sun as dimmed as in shadow. Unified interiors add half of `MOHD`'s ambient to their colors. `c29` and window light aren't drawn.
- **The floor color** for doodads and creatures is `2 * mocv`, plus `MOHD`'s color on the unified path, or `MOHD`'s color alone with no floor.
- **Indoor doodads:** parts whose M2 material has flag `0x1`, such as a lantern's glass, take no light at all. The rest are drawn unlit, tinted by `MOHD`'s ambient plus their `MODD` color, both stored as `0xAARRGGBB`, and shaded from one direction, outward from the middle of their group, as in acazuc's client. A side facing away keeps 45% of the light, by eye. No reference states the real formula, and `MODD` alpha below 255 may mean a `MOLT` light, which is not used. Alone these colors can give black or past white: 161 of 858 doodads in `MD_CRYPT_C` have both at zero. So a doodad with no color takes the `MOCV` on the floor under it, and every result has its brightness limited, by eye.
- **Indoor creatures:** the `MOCV` under their feet, keeping less of its color than doodads, since beside a hearth raw `MOCV` turns skin orange. It replaces the sky's light, with a little darkening on surfaces facing down so the body keeps its shape, and is given as emission so they don't darken with ambient occlusion.
- **Ambient occlusion** isn't in the client's data. Godot's only dims a lit surface's ambient light, so opaque indoor surfaces ignore all lights, and divide their baked color by the sky's ambient for it to be multiplied back.

### Portals

`MOPV` holds corners, `MOPT` a corner range and plane (20 bytes), and `MOPR` a portal, the group behind it and the side it's seen from (8 bytes). Interior parts can stick out of the ground, such as Undercity's chains, so they can only be hidden by portals, not by distance. `WmoPortals` starts from the indoor groups whose boxes hold the camera, or else from the exterior groups (flag `0x8`), and only follows a portal on screen, through the part of the screen it covers. The client uses the BSP tree for which group the camera is in, and this uses boxes, which can overlap.

## Placing models

`MDDF` and `MODF` positions run east, up and south from the map's north-west corner, so they're Godot's axes with the origin moved. `MDDF` scale is a `u16` of 1024ths; WMOs have none. Positions are taken relative to the tile's corner to stay precise far from the map's middle.

`WowCoords.TilePlacement` rotates around Y by `rot.y - 90`, Z by `-rot.x`, then X by `rot.z`, as WoWModelViewer does. `MODF` stores each WMO's world bounds, and a test compares them with the transformed root bounds: the median error is about 0.002 yards on all four continents, including tilted buildings, and at least 96% are within a yard. The exceptions, up to 79 yards off, are specific buildings such as `OILPLATFORMSMALL`, whose stored bounds look stale rather than the rotation being wrong, since others with the same rotations match.

A WMO's doodads (`MODD`) are in its own space, with a quaternion rotation whose axis converts like a vector. Server positions are WoW X north, Y west, Z up; `WowCoords` converts them as `godot = (-wowY, wowZ, -wowX)`, and orientations turn left from north.

## DBC

- Fields are 32 bits. `DbcFile` reads them untyped, and the record classes give them meaning. Field numbers here count from 0, the id.
- Localized strings take 16 slots plus a flags field. A client only fills in its own slot, and enGB uses the enUS slot, so typed records need the source's locale.
- String offsets can point into the middle of another string (`Forest` inside `Elwynn Forest`), so a string is read from its offset to the next zero, not looked up as a whole.
- The wiki at wowdev.wiki blocks scripts, so it needs a real browser. Its pages on `DB/Light`, `DB/LightIntBand`, `ADT/v18` and `WMO` confirmed what's written here.

Tables not covered elsewhere:

- **Map** (66 fields): 1 the directory, 5 the name, 57 the `LoadingScreens` row, whose 2 is the picture's path.
- **AreaTable** (36 fields): 1 map, 2 parent, 7 and 8 sounds, 11 the name.
- **AreaTrigger:** 1 map, 2 to 4 the position, 5 a radius, or when it's 0, 6 to 8 a box's size turned by 9. The client sends one when the player walks in (see Area triggers below); instance entrances are these.
- **FactionTemplate:** 1 faction, 2 flags, 3 its own mask, 4 friendly mask, 5 hostile mask, 6 to 9 enemy factions, 10 to 13 friends. Listed enemies and friends decide first, then the masks.
- **TaxiPathNode:** 1 path, 2 index, 3 map, 4 to 6 the position in WoW coordinates, 7 flags (1 a teleport, 2 a stop), 8 the stop's delay, 9 and 10 arrival and departure events.
- **GameObjectDisplayInfo:** 1 the model, a `.wmo` kept as it is and anything else read as `.m2`.
- **Ground cover:** `GroundEffectTexture` fields 1 to 4 are `GroundEffectDoodad` rows, 5 to 8 their weights, 9 an amount and 10 the `TerrainType` row. `GroundEffectDoodad` field 1 is a model under `World\NoDXT\Detail\`. Treating the amount as a count per cell (capped at 16), with random positions, is a guess, as no reference says how the client uses it.

## Creature displays

`CreatureDisplayTable.Resolve` turns a display id into a `CreatureLook`. The rules follow WoWModelViewer's `charcontrol.cpp`.

- **CreatureDisplayInfo** (16 fields): 1 model row, 2 sound row, 3 extra row, 4 scale, 6 to 8 skins, 12 an `NPCSounds` row (1 greeting, 2 farewell, 3 annoyed). A skin named `Foo` is `Foo.blp` beside the model, and fills texture types 11 to 13.
- **CreatureModelData** (28 fields): 2 path, 4 scale, 13 sound row.
- **CreatureDisplayInfoExtra** (21 fields): 1 race, 2 sex, 3 skin, 5 hair style, 6 hair color, 7 beard, 8 to 18 items, 20 baked texture. The items run head, shoulder, shirt, chest, belt, pants, boots, wrists, gloves, tabard, cape. The bake already paints clothes and face onto the body, so only geosets and worn models are left to do.
- **Texture types:** 1 is `Textures\BakedNpcTextures\<bake>`, 6 is hair from `CharSections`, 8 is fur, and 2 is the cape, under `Item\ObjectComponents\Cape\`.
- **CharHairGeosets** (6 fields): 1 race, 2 sex, 3 style, 4 geoset, 5 whether to show the scalp, which is geoset 1.
- **CharacterFacialHairStyles** (8 fields) has no id: 0 race, 1 sex, 2 style, then the geosets for groups 100, 300 and 200, in that order.
- **ItemDisplayInfo** (25 fields): 1 and 2 models, 3 and 4 their textures, 5 the icon, 7 to 9 geoset groups, 13 and 14 `HelmetGeosetVisData` rows for male and female, 15 to 22 body texture pieces (see Player characters).
- **HelmetGeosetVisData** (8 fields): 1 hair, 2 to 4 the beard groups, 5 ears. Each is a mask of the races it applies to, as `1 << race`. WoWModelViewer has this code commented out and wow.export doesn't use the table, so the reading comes from the data: `4094` is exactly races 1 to 11, and many hair masks leave out bit 6, Tauren, whose hair is horns. Fields 6 and 7 aren't used, and their meaning isn't known. A helm that hides hair shows the scalp, and hidden beards and ears go to 1.
- **Item.dbc:** 1 class, 2 subclass, 3 a sound subclass (overrides the subclass when not -1), 4 material (1 metal, 2 wood), 5 the ItemDisplayInfo row, 6 the InventoryType. A server gives creatures' held items as item ids, so this is how they get a look.
- **Geosets:** each hundred is a group that shows one member, and every group starts at 1, except beards at 0 and ears at 2. Geoset 0 and every `x00` always show, and 2 to 99 are hair styles. Later items overrule earlier ones, so the dressing order matters. Gloves above 1 hide the wrists group (800). A robe (group 13 at 2) hides boots and tabard.
- **Worn models:** a head is `Item\ObjectComponents\Head\<model>_<race prefix><M or F>.m2`, using `ChrRaces` field 6, at attachment 11. Shoulders use models 1 and 2, at attachments 6 and 5. Weapons come from `Item\ObjectComponents\Weapon\`, or `Shield\` for one at attachment 0. Weapons aren't sheathed.

## Player characters

A player has no baked texture, so its body is painted from pieces, as WoWModelViewer 0.7.0.6's CharControl::RefreshModel, AddEquipment and CharTexture::compose do. `CreatureDisplayTable.ResolveCharacter` gives the pieces and `CharacterTexture.Compose` paints them.

- **The model** is ChrRaces' male or female display (columns 4 and 5), through CreatureDisplayInfo as for any creature.
- **The body texture** is 512 square, in WoWModelViewer's regions at twice their 256 grid: arms, hands and face on the left half, torso, legs and feet on the right. Each piece is stretched to its region and drawn by its alpha, lowest layer first, and the result is opaque.
- **CharSections** (10 fields) rows are race, sex, section, three textures, flags, variation and color. Section 0 is the skin (texture 1 the base, layer 0, and texture 2 the fur), 4 the underwear (legs upper and torso upper, layer 1), 1 the face (variation is the face, color the skin; face lower and upper, layer 1), 2 the facial hair (variation the style, color the hair color; layer 2) and 3 the hair (texture 1 is the hair model's, and textures 2 and 3 are the scalp on face lower and upper, layer 3, unless CharHairGeosets says the style is bald). The first matching row is used. Flag 1 marks a choice players can make and flag 4 one only Death Knights get. An orc hair style with no texture borrows style 0's.
- **Gear** paints by slot, in WoWModelViewer's slot order (another order with a robe), from layer 10: ItemDisplayInfo's columns 15 to 22 are arm upper, arm lower, hand, torso upper, torso lower, leg upper, leg lower and foot, in `Item\TextureComponents\<Region>Texture\`. A name's file is tried with the sex's suffix `_M` or `_F`, then `_U`, then bare; one whose second-to-last letter is L (leggings) tries `_U` first. Chest and shirt paint the arms and torso, and the legs too if a robe (inventory type 20, or group field 9 at 1); the belt torso lower and leg upper; bracers arm lower; pants the legs; gloves the hand and arm lower; boots leg lower and foot; a tabard the torso.
- **Starting outfits**: `CharStartOutfit.dbc` rows are an id, then race, class, sex and outfit as four bytes of one column, then 24 item ids, 24 ItemDisplayInfo rows and 24 InventoryTypes. The inventory type says the slot; a second one-handed weapon goes in the off hand.
- **Hiding:** a hidden helm or cloak removes both its geosets and its worn model. In VR the player's own head bone is shrunk and the shoulder pieces hidden.

## Creature sounds

- **Which row:** `CreatureDisplayInfo` field 2, or `CreatureModelData` field 13 when that's 0, is a `CreatureSoundData` row.
- **CreatureSoundData** (38 fields): 1 exertion, 2 critical exertion, 3 injury, 4 critical injury, 5 crushing blow, 6 death, 9 footstep, which is an id for `FootstepTerrainLookup` and not a sound, 10 aggro, 11 wing flap, 14 to 18 fidgets, 19 to 22 a beast's own attack sounds (a wolf's bite), 24 loop, and 31 and 32 fidget delays as floats. The others are `SoundEntries` rows too. Field 25 is 0 in all but 2 rows, so it isn't an impact surface.
- **Footsteps:** the ground's `GroundEffectTexture` row gives a `TerrainType` row, whose field 4 is the terrain's sound. **FootstepTerrainLookup** (5 fields): 1 creature footstep id, 2 terrain sound, 3 dry `SoundEntries` row, 4 wet.

## Server protocol

The 3.3.5a client protocol as AzerothCore speaks it, in `src/WowVR.Net`. Checked against AzerothCore's `AuthSession.cpp`, `WorldSocket.cpp`, `Object.cpp`, `Unit.cpp` and `MovementPacketBuilder.cpp`. VR players' poses go in their own packets; see `vr-multiplayer-protocol.md`.

### Connecting

- **Login** (authserver, port 3724): the challenge's four-character codes go in reversed (`68x\0`, `niW\0`, `SUne`). SRP6 uses SHA-1 and k = 3, with g and N as the server sends them (7 and 32 bytes on AzerothCore), all as little-endian numbers. The username and password are upper-cased, and x = H(salt, H(USER ":" PASS)). The session key K interleaves the hashes of S's even and odd bytes, after dropping its leading zero bytes in pairs, and is 40 bytes. M1 = H(H(N) xor H(g), H(USER), salt, A, B, K). The version hash can be zeros unless the server sets `StrictVersionCheck`.
- **Realm list**: asked for with `0x10` and a 4-byte zero. The answer is a command byte, a 2-byte size, then a 4-byte zero and a 2-byte count. Each realm has a type, a lock byte, flags, a name, an `ip:port` string, a float population, a character count, a timezone and an id, plus 5 bytes of version when flag 4 is set. A realm at `127.0.0.1` or `localhost` is reached at the auth server's host.
- **World headers**: from the server, a big-endian 2-byte size (3 bytes when the first byte's top bit is set) counting the 2-byte opcode. From the client, a big-endian 2-byte size and a 4-byte little-endian opcode. After the auth session, headers alone are ARC4-encrypted, dropping 1024 bytes, with keys HMAC-SHA1(seed, K). The seed `CC98AE04...` decrypts what the server sends, and `C2B3723C...` encrypts what the client sends.
- **Auth session**: build, a zero, the account (upper-cased), a zero, the client seed, two zeros, the realm id, 8 zero bytes, H(ACCOUNT, 4 zero bytes, client seed, server seed, K), and an addon list. The list can be just a 4-byte zero size, but not missing. `SMSG_AUTH_RESPONSE`'s first byte is 12 for success and 27 for queued, with the place at byte 11.
- **Keeping alive:** `CMSG_PING` (serial, 0) every 30 seconds, also on the character list. `SMSG_TIME_SYNC_REQ` carries a counter, answered with it and the client's milliseconds since the session began, which is also the time in movement packets.
- **Logging out:** `CMSG_LOGOUT_REQUEST` is empty; the response is a result (0 ok, 1 in combat, 3 falling) and an instant byte, and `SMSG_LOGOUT_COMPLETE` puts the same connection back at the character list.

### Characters

- **Character list** (`SMSG_CHAR_ENUM`): a byte count, then per character a guid, name, race, class, sex, skin, face, hair style and color, facial hair, level, zone, map, position, guild, flags (`0x400` hides the helm, `0x800` the cloak, `0x2000` a ghost), customization flags, a first-login byte, 12 bytes of pet, and 23 slots of a 4-byte ItemDisplayInfo row, a 1-byte InventoryType and a 4-byte enchant aura. The first 19 slots are the equipment, head first.
- **Making a character** (`CMSG_CHAR_CREATE`): the name, then a byte each of race, class, sex, skin, face, hair style, hair color, facial hair and outfit. `SMSG_CHAR_CREATE`'s byte is `0x2F` for success, else a reason: AzerothCore's `ResponseCodes`. Deleting sends the guid, and `0x47` is success.
- **Entering:** `CMSG_PLAYER_LOGIN` is the guid; `SMSG_LOGIN_VERIFY_WORLD` is map, position and orientation. `SMSG_LOGIN_SETTIMESPEED`'s packed time holds minutes in bits 0 to 5 and hours in 6 to 10.

### Objects

- **Object updates**: a 4-byte block count, then blocks of a type byte: 0 values, 1 movement, 2 create, 3 create of one already known, 4 out of range (a count and packed guids), 5 near objects. A create block has a packed guid, an object type, a movement block and a values block. A values block is a **byte** count of 32-bit mask words, the mask, then one 32-bit value per set bit. `SMSG_COMPRESSED_UPDATE_OBJECT` is the inflated size, then zlib. `SMSG_DESTROY_OBJECT` starts with a plain guid.
- **Movement block** (2-byte flags): `0x20` a living unit: its movement info, nine speeds (walk, run, run back, swim, swim back, flight, flight back, turn, pitch), and a spline when movement flag `0x08000000` is set. Otherwise `0x100` a position with a packed transport guid, offset, orientation and a float, or `0x40` a stationary position and orientation. Then `0x08` and `0x10` a `uint32` each, `0x04` a packed guid, `0x02` a transport's path progress in milliseconds, `0x80` a `uint32` and a float, and `0x200` a packed rotation.
- **A create block's spline:** flags, then a final angle (`0x20000`), target guid (`0x10000`) or point (`0x8000`), the time passed, duration, id, 12 bytes of duration mods and vertical acceleration, the effect start, the point count and points, a mode byte and the destination. The points include the server's padding copies of its ends. A cyclic ground spline ends on a stand-in point, dropped.
- **Monster moves**: a packed guid, a byte, the start point, a spline id, and a facing type: 0 none, 1 stop (nothing after), 2 a spot (12 bytes), 3 a target (guid), 4 an angle. Then the spline flags, the animation (a byte and a `uint32`) if flag `0x200000` is set, the duration in ms, the parabola (a float and a `uint32`) if `0x800` is set, and the point count. Flying or Catmull-Rom splines (`0x2000`, `0x40000`) list their points. Linear ones give the end point, then each middle point as a 32-bit offset from the middle of start and end. The offset holds X in 11 bits, Y in 11 and Z in 10, all signed quarter yards, subtracted from the middle. `SMSG_COMPRESSED_MOVES` inflates to records of a size byte, a 2-byte opcode and the packet.
- **Update fields**, in 32-bit words: object entry 3, scale 4; unit `UNIT_FIELD_BYTES_0` 23 (race, class, sex, power type in bytes 0 to 3), health 24, power 25 to 31 by power type, max health 32, max power 33 to 39, level 54, faction template 55, held items 56 to 58 (item ids), unit flags 59, display 67, dynamic flags 79, NPC flags 82. Unit flags `0x80000` in combat, `0x2`, `0x100`, `0x200` or `0x2000000` not attackable, `0x2000000` not selectable. Dynamic flags 1 lootable, `0x4` tapped, `0x8` tapped by the player.
- **Player fields:** player flags 150 (`0x10` ghost), `PLAYER_BYTES` 153 (skin, face, hair style, hair color), `PLAYER_BYTES_2` 154 (facial hair in byte 0), the shown item of each of the 19 equipment slots from `PLAYER_VISIBLE_ITEM_1_ENTRYID` 283, every second word, the other being its enchantment; item guids from 324 (2 words each: 19 worn, 4 bags, 16 backpack), XP 634, next level 635, money 1170. Other players come as object updates with their looks in these fields.
- **Other objects:** an item's stack count is word 14; a bag's slots and item guids start at 64 and 66; a corpse's owner is word 6; a dynamic object's caster is 6, spell 9 and radius 10 (a float).
- **Queries:** `CMSG_CREATURE_QUERY` and `CMSG_GAMEOBJECT_QUERY` send the entry and guid; a reply whose entry has its top bit set means unknown. A game object's reply is entry, type, display, four names, an icon, a cast caption, a string, then 24 `uint32`s of data. `CMSG_NAME_QUERY` sends a guid; the reply is a packed guid, a byte (0 found) and the name. `CMSG_ITEM_QUERY_SINGLE` is under Items.
- **Packed rotation** (game objects) is a 64-bit quaternion: X in the top 22 bits at 2^21, Y and Z in 21 bits each at 2^20, and W made positive. Without one, the orientation turns around Z.

### Moving

- **Movement info**: flags, a 2-byte second set of flags, a time, the position and orientation; the transport's packed guid, offset, orientation, time and seat when flag `0x200` is set (plus a `uint32` when flags2 `0x400` is); the pitch when swimming or flying or flags2 `0x20`; the fall time; the jump's vertical speed, sine, cosine and horizontal speed when flag `0x1000` is set; and spline elevation when `0x4000000` is.
- **Flags:** `0x1` forward, `0x2` backward, `0x4` and `0x8` strafe left and right, `0x10` and `0x20` turn left and right, `0x100` walking, `0x200` on a transport, `0x400` no gravity, `0x800` rooted, `0x1000` falling, `0x2000` falling far, `0x200000` swimming, `0x400000` ascending, `0x800000` descending, `0x1000000` can fly, `0x2000000` flying, `0x8000000` on a spline, `0x10000000` water walking, `0x40000000` hovering.
- **Which packet:** a real client sends `MSG_MOVE_START_FORWARD`, `_BACKWARD`, `_STRAFE_LEFT`, `_STOP`, `_STOP_STRAFE`, `_START_SWIM`, `_STOP_SWIM` and the like when the flags change, a heartbeat every half second while moving, and `MSG_MOVE_SET_FACING` when turning on the spot. The first move after login or a teleport is a heartbeat. Without an anticheat module the server takes any position on the map. A Z below the map's minimum height kills the character.
- **Jumping:** `MSG_MOVE_JUMP` at take-off, with flag `0x1000` and the vertical speed sent negative (-7.96 for a normal jump), the sine and cosine of the direction and the horizontal speed. Walking off an edge falls with a vertical speed of 0. `MSG_MOVE_FALL_LAND` ends it, with the time in the air as the fall time. Gravity is 19.29 yards/s² and the fall speed is capped at 60.15.
- **Speeds** by default: walk 2.5, run 7, run back 4.5, swim 4.72, swim back 2.5, flight 7, flight back 4.5.
- **Other units' moves** come as the same `MSG_MOVE_*` opcodes, each a packed guid and movement info. Their position is carried on at the speed their flags call for (walking with `0x100`). Their flags pick clips: swimming or flying 41 to 45, in the air 38 after a jump (upward speed) or else 40, 37 at take-off and 39 on landing, backwards 13.
- **The player on a path:** a monster move (or a create block's spline) for the player's own guid, as Charge's, carries the player along it facing the way it goes; the client sends nothing until it ends.
- **Teleports**: the server ignores all movement while it waits for a teleport to be acknowledged, for good if it never is. A near teleport comes as `MSG_MOVE_TELEPORT_ACK` (packed guid, counter, movement info), answered with the packed guid, the counter and a time. Another map comes as `SMSG_TRANSFER_PENDING` and `SMSG_NEW_WORLD` (map, position, orientation), answered with an empty `MSG_MOVE_WORLDPORT_ACK` once the client has loaded it, after which the server sends everything there again. Dying and releasing teleports the spirit to the graveyard this way.
- **Forced changes**: `SMSG_FORCE_*_SPEED_CHANGE` (packed guid, counter, a byte for run only, the speed), `SMSG_MOVE_SET_CAN_FLY` and `SMSG_FORCE_MOVE_ROOT` and their opposites (packed guid, counter) each want an ack, the opcode after the server's, of the packed guid, counter and movement info, with the speed, or a float of 1 or 0 for flying. An ack with a faster speed than the server's gets the client kicked.
- **Area triggers:** walking into an `AreaTrigger.dbc` shape on the map sends `CMSG_AREATRIGGER` with its id; the server teleports into instances this way.

### Transports

Ships and zeppelins are game objects of type 15. The server sends only how far into its cycle a transport is (the movement block's `0x02` progress), so `TransportPath` works out the rest as AzerothCore's transport manager does.

- **Path:** the game object query's data 0 is a `TaxiPath` id, data 1 the speed (30 if 0) and data 2 the acceleration (1 if 0). The path is a Catmull-Rom spline through its `TaxiPathNode` rows, whose first and last are only control points, and whose segments the server measures in 3 steps. A node with flag 2 is a stop for its delay, with speeding up and slowing down around it; flag 1 or a change of map is a jump. Heading is the path's direction plus a half turn.
- **Riding:** moves on a deck carry flag `0x200` with the transport's guid, the offset turned into the transport's frame, the orientation relative to it, and a time.
- **Crossing maps:** after the server moves the transport to its other map, the player's own create block there has the on-transport flag; the player stands at the transport's position plus the offset once it arrives.

### Chat

- `CMSG_MESSAGECHAT` is a type, a language (the race's: 7 for the Alliance, 1 for the Horde; universal is refused), a target name for whispers, and the text. Commands are sent as chat starting with a dot.
- `SMSG_MESSAGECHAT` has a type byte, the language, sender guid and 4 bytes, then by type a name (with a length first for monsters), a channel name for channels, the receiver guid, a 4-byte length and the text, then a tag byte. `SMSG_GM_MESSAGECHAT` adds a length and name. GM commands answer as system lines, and `.gps` reports on the selected unit, which the server keeps across logins, rather than the player.
- **Markup:** `|cAARRGGBB` and `|r` color, `|Hkind:id:...|h[Name]|h` links (item, spell, quest, enchant, talent, achievement, trade, glyph), `|T...|t` textures, `|n` a new line and `||` a bar. A sent item link is `|cff<quality color>|Hitem:id:0:0:0:0:0:0:0:level|h[Name]|h|r`; AzerothCore checks its name and color against the item. Spell links are colored `ff71d5ff`.

### NPCs, gossip and quests

- **What a right click sends**, as the client chooses by NPC flags: a ghost at a spirit healer (`0x4000` or `0x8000`) `CMSG_GOSSIP_HELLO`; gossip (`0x1`) `CMSG_GOSSIP_HELLO`; quest giver (`0x2`) `CMSG_QUESTGIVER_HELLO`; vendor (`0x80`) `CMSG_LIST_INVENTORY`; a lootable corpse `CMSG_LOOT`; anything else gossip. Each sends the guid. Turning and greeting is the client's own: the server isn't told. The greeting, farewell and annoyed sounds are the display's `NPCSounds`.
- **Gossip:** `SMSG_GOSSIP_MESSAGE` is the NPC, a menu, a text id, a count of options (index, icon byte, coded byte, money, text, box text), then a count of quests. A quest item is id, icon, level, flags, a repeatable byte and the title. `CMSG_NPC_TEXT_QUERY` sends the text id and a zero guid; the reply is the id and 8 entries of a probability, two texts, a language and 6 emote numbers. Texts use `$N` name, `$B` line break, `$C` class, `$R` race and `$g male:female;`.
- **Quest list:** the NPC, a title, two `uint32`s, a **byte** count and quest items. Icon 4 means ready to hand in (`CMSG_QUESTGIVER_COMPLETE_QUEST`); anything else asks for details (`CMSG_QUESTGIVER_QUERY_QUEST`: guid, quest, a byte 1).
- **Details:** the NPC, the sharer, the quest, title, details, objectives, a byte, flags, a `uint32`, a byte, then unless flag `0x200` hides them, choice and fixed rewards (count, then item, count, display). Accepting sends guid, quest and a zero.
- **Request items:** after the texts, six `uint32`s (emote, close on cancel, flags and others), the money, a count of items (item, count, display), then 3 if it can be completed. **Offer reward:** a byte, flags, players, a count of emotes (8 bytes each), then the choices and rewards; `CMSG_QUESTGIVER_CHOOSE_REWARD` sends guid, quest and the choice's index. `SMSG_QUESTGIVER_QUEST_INVALID` carries a reason. Quest giver status (the marks over heads) isn't handled.

### Items, vendors and loot

- **Slots:** bag 255 is the player: 0 to 18 worn, 19 to 22 bags, 23 to 38 the backpack.
- **Equipping:** `CMSG_AUTOEQUIP_ITEM` is a bag and slot byte; taking off is `CMSG_AUTOSTORE_BAG_ITEM` with bag, slot and 255. `CMSG_USE_ITEM` is bag, slot, a zero byte, a zero `uint32`, the item's guid, a zero `uint32`, a zero byte and target flags 0. A failure's first byte is the reason.
- **Item query:** `SMSG_ITEM_QUERY_SINGLE_RESPONSE` as AzerothCore's `HandleItemQuerySingleOpcode` writes it: entry (top bit set for unknown), class, subclass, a sound override, four names, the display, quality, two sets of flags, prices and inventory type, the classes, races, item level, required level, skill and rank, spell, honor and city rank, reputation faction and rank, max count, stack size, bag slots, a count of stats (type and value each; 0 to 7 basic stats, the rest ratings), two scaling fields, two damages (min and max as floats and a school), armor and six resistances, the delay, ammo type and ranged range, five spells (id, trigger: 0 use, 1 equip, 2 chance on hit; charges, cooldown, category, category cooldown), bonding, the description, then page text, language, page material, the quest it starts, lock, material, sheath, random property and suffix, block, item set, durability, area, map, bag family, totem category, three sockets (color: 1 meta, 2 red, 4 yellow, 8 blue; and content), the socket bonus and more.
- **Vendors:** `SMSG_LIST_INVENTORY` is the vendor, a byte count, then per item its slot, item, display, stock (-1 unlimited), price, durability, buy count and extended cost. Buying sends vendor, item, slot, count and a zero byte; selling the vendor, the item's guid and a count.
- **Loot:** `SMSG_LOOT_RESPONSE` is the corpse, a loot type (0 an error, whose reason follows), gold, a byte count, then per item a slot byte, item, count, display, two `uint32`s and a slot type (0 or 3 can be taken). The client takes it with `CMSG_LOOT_MONEY`, `CMSG_AUTOSTORE_LOOT_ITEM` (slot) for each item, and `CMSG_LOOT_RELEASE`.

### Game objects and doors

On a server every game object and creature comes from the server; spawn files are only for exploring offline.

- **Fields:** flags word 9, faction 15, and `GAMEOBJECT_BYTES_1` word 17 with the state in byte 0 and the type in byte 1. Display is word 8.
- **Types:** 0 door, 1 button, 3 chest and 10 goober open and close, with state 0 meaning open (or pulled). An open one plays clip 146 and a closed one 148, holding the last pose; a door with neither clip is hidden while open. An open door loses its collision. Type 15 is a transport. Display 0 isn't drawn.
- **Using:** `CMSG_GAMEOBJ_USE` with the guid. The client treats types 0, 1, 3, 7, 10, 13, 18, 19, 22, 23 and 25 as clickable.

### Death

Health 0 without the ghost flag is a corpse. Releasing sends `CMSG_REPOP_REQUEST` with a zero byte. A ghost asks `MSG_CORPSE_QUERY` (empty) and gets a found byte, the map and position; `SMSG_CORPSE_RECLAIM_DELAY` is milliseconds, and `CMSG_RECLAIM_CORPSE` sends the player's own guid. A spirit healer's `SMSG_SPIRIT_HEALER_CONFIRM` (a guid) is answered with `CMSG_SPIRIT_HEALER_ACTIVATE` and that guid.

### Melee

- **Swinging:** `CMSG_ATTACKSWING` sends the target's guid and `CMSG_ATTACKSTOP` is empty; changing target while attacking sends a new swing. `SMSG_ATTACKSWING_NOTINRANGE`, `_BADFACING`, `_DEADTARGET` and `_CANT_ATTACK` say why it didn't.
- **Attackers:** `SMSG_ATTACKSTART` (two full guids) and `SMSG_ATTACKSTOP` (two packed guids and a `uint32`) come for every unit in view, not only the player. A unit stands in its ready clip between them.
- **The server's report:** `SMSG_ATTACKERSTATEUPDATE` is the hit flags, two packed guids, the damage, the overkill, a count of damage parts (school, float and integer amount each), then absorbs (flags `0x20` or `0x40`) and resists (`0x80` or `0x100`) per part, the victim's state, two `uint32`s and the blocked amount when `0x2000` is set (AzerothCore's `Unit::SendAttackStateUpdate`). Flags: `0x4` off hand, `0x10` miss, `0x200` critical, `0x2000` blocked, `0x10000` glancing, `0x20000` crushing, `0x40000` no animation. States: 0 untouched, 1 hit, 2 dodged, 3 parried, 5 blocked, 6 evaded, 7 immune. A dodge or parry doesn't set the miss flag.
- **Clips** (AnimationData): 16 to 19 attacks unarmed, 1H, 2H and 2H loose (polearms, staves, spears), 87 the off hand's and 117 the off hand's unarmed; 20 to 23 parries the same way, 24 shield block, 30 dodge; 25 to 28 standing ready; 9 combat wound and 10 combat critical, falling back to 8 and 36. Fist weapons are held as unarmed.
- **Attack clip events:** `$CSS` is when the swing's whoosh sounds, and `$CST` (characters) or `$CAH` (kobolds and other creatures) when the blow lands; `$CPP` comes first in each. Where a clip has none, a quarter and four tenths of its length stand in, by eye. Damage text and sounds wait for the blow.
- **WeaponImpactSounds** (23 fields): 1 weapon subclass, 2 whether the weapon is metal, 3 to 12 the sounds on ten surfaces and 13 to 22 their criticals. The surfaces, from the sounds' names: flesh, chain, plate, metal shield, wooden shield, parried by metal, parried by wood, wood, stone, ethereal. Subclass 13 (fist weapons, "Unarmed_Generic") stands for a bare hand.
- **WeaponSwingSounds2** (4 fields): 1 light, medium or heavy, 2 critical, 3 the sound.
- **Guesses:** what a creature's hide sounds like isn't in the tables found: creatures sound as flesh, and players by their chest (mail as chain, plate as plate). Light swings are daggers and fist weapons, heavy ones two-handers. A plain swing grunts and a plain hit cries half the time; criticals and crushing blows always do.
- **Range:** the server measures spells from the units' middles plus both combat reaches (1.5 for players and most creatures), and melee as both reaches plus 4/3, at least 5 yards. The client uses the larger of 1.5 and the target's model radius as its reach.

### Auras and combat logs

- **Auras:** `SMSG_AURA_UPDATE_ALL` (0x495) and `SMSG_AURA_UPDATE` (0x496) are the unit's packed guid, then per slot a `uint8` slot and a `uint32` spell, 0 for a slot emptied; otherwise flags, the caster's level and the stacks or charges (`uint8` each), the caster's packed guid unless flag `0x08` says it's the unit itself, and the most and remaining milliseconds when flag `0x20` is set. `0x10` is positive and `0x80` negative. `CMSG_CANCEL_AURA` (0x136) takes the spell.
- **Spell damage:** `SMSG_SPELLNONMELEEDAMAGELOG` (0x250) is target, caster, spell, damage, overkill, school (`uint8`), absorbed, resisted, two bytes, blocked and hit flags (`0x2` critical). `SMSG_SPELLHEALLOG` (0x150) is target, caster, spell, heal, overheal, absorbed and a critical byte.
- **Periodic:** `SMSG_PERIODICAURALOG` (0x24E) is target, caster, spell, a count of 1 and the aura type, then for damage (3, 89) the damage, overkill, school (a `uint32` here), absorbed, resisted and a critical byte, for heals (8, 20) the heal, overheal, absorbed and critical, and for power (21, 24, 64) the power type and amount.
- **Misses:** a spell go's misses are a guid and a `SpellMissInfo` each (1 miss, 2 resist, 3 dodge, 4 parry, 5 block, 6 evade, 7 immune, 9 deflect, 10 absorb, 11 reflect, which carries one more byte).

### Spells

- **Spell.dbc** has 234 fields on build 12340, as AzerothCore's `SpellEntry`: category 1, attributes 4 (`0x40` passive, `0x80` hidden from the spellbook), AttributesEx 5 (`0x4` and `0x40` a channel), attributes 2 at 6 (`0x20` auto-repeat), the forms it can be cast in 12 (a mask of `1 << (form - 1)`), target flags 16 (`0x40` a place on the ground), cast time index 28 (into `SpellCastTimes.dbc`, whose column 1 is milliseconds), cooldown 29, category cooldown 30, proc chance 35, charges 36, duration 40 (a `SpellDuration` row: id, base, per level and most, in milliseconds), power type 41 and cost 42, power per second 44, range 46, speed 47, stacks 49, die sides 74 to 76, effects 71 to 73, base points 80 to 82 (a value is base + 1 to base + die sides), first implicit targets 86 to 88, radius 92 to 94, aura types 95 to 97, periods 98 to 100, multiple values 101 to 103, chain targets 104 to 106, misc values 110 to 112, triggered spells 116 to 118, the visual 131, the icon 133 (into `SpellIcon.dbc`, whose column 1 is a path without `.blp`), then name 136, rank 153, description 170 and the aura's text 187, each 16 locale slots and flags, a cost in percent of base mana 204, the global cooldown's category 205 and length 206, and 232 a `SpellDescriptionVariables` row, whose text is lines of `$name=expression` used as `$<name>`. Fireball's first rank (133) is a 1.5-second cast with a 1.5-second global cooldown.
- **Descriptions:** `SpellText` reads the codes. Stat codes such as `$AP` and `$MWB` count as 0, so a weapon-based part reads 0.
- **Radius and range:** `SpellRadius.dbc` is an id, then yards. `SpellRange.dbc` is an id, the least ranges at an enemy and a friend, the most at each, then flags (1 melee range). Blizzard's first rank has an 8-yard radius and reaches 30; Fireball reaches 35.
- **Needing a form:** as AzerothCore's `CheckShapeshift` has it, an unshifted player can't cast a spell whose form mask is set unless attributes 2 has `0x80000`. The mask alone isn't enough: Lesser Heal lists Spirit of Redemption (form 32).
- **The spellbook** lists the known spells that `SkillLineAbility.dbc` (skill line 1, spell 2) teaches. Its tabs are the skill lines of `SkillLine.dbc` category 7 (column 1; the name is column 3 and the icon 37), except pets', which `CreatureFamily.dbc` names in columns 5 and 6; the rest is General. Category 12 is a mix of spells everyone knows: Auto Attack and Summon Friend show, Opening and Duel are hidden by attribute `0x80`, and Honorless Target shows only on a GM taught everything.
- **What a spell aims at** comes from its effects' first targets: 6 an enemy, 21, 57 and 61 a friend, 25 anyone, 28 to 30 and 87 a place. `CMSG_CAST_SPELL` is a cast count, the spell, a flags byte, then target flags (`0x2` a unit, with its packed guid; `0x40` a place, with a packed transport guid of 0 and the position), or 0 for the caster. `CMSG_CANCEL_CAST` is a zero byte and the spell, `CMSG_CANCEL_CHANNELLING` the spell.
- **At login:** `SMSG_INITIAL_SPELLS` is a byte, a 2-byte count and per spell a 4-byte id and 2 bytes, only active ranks, then cooldowns. `SMSG_ACTION_BUTTONS` is a state byte (2 clears) then 144 buttons, each the id in 24 bits and the kind above (0 spell, `0x40` macro, `0x80` item); `CMSG_SET_ACTION_BUTTON` sends a slot byte and one. `SMSG_SUPERCEDED_SPELL` moves an old rank's buttons to the new one.
- **Casting:** `SMSG_SPELL_START` and `_GO` are the item or caster and the caster as packed guids, the cast count, spell, flags (`0x1` the server's own cast) and a time, which in a start is the cast's length. A go then has a byte count of hit guids (full 8 bytes each) and a byte count of misses, then the targets: a mask, then a packed unit guid for `0x2`, `0x200`, `0x800`, `0x8000` or `0x10000`, a packed item guid for `0x10` or `0x1000`, a packed guid and 12 bytes for `0x20`, and a packed guid and position for `0x40`. A start has the targets without the lists.
- **Channels:** a go is followed by `MSG_CHANNEL_START` (packed guid, spell, duration), and `MSG_CHANNEL_UPDATE` (packed guid, time) of 0 ends it. The server ends a channel before reporting it was interrupted.
- **Failures:** `SMSG_CAST_FAILED` (count, spell, reason) to the caster and `SMSG_SPELL_FAILURE` (packed guid, count, spell, reason); `SMSG_SPELL_FAILED_OTHER` (packed guid, count, spell) tells others. Reasons are AzerothCore's `SpellCastResult`, 27 (and 0) being ones not to report.
- **Cooldowns are the client's to work out**: AzerothCore sends `SMSG_SPELL_COOLDOWN` only for pets' and vehicles' spells, so a player's come from Spell.dbc when the spell goes off, the global one from when it's cast, given back if it fails. `SMSG_COOLDOWN_EVENT` starts one, and `SMSG_CLEAR_COOLDOWN` ends one.

### Spell visuals

- **SpellVisual.dbc** (32 fields), from Spell.dbc 131: kits for the precast 1, cast 2, impact 3, state 4, state done 5 and channel 6, a missile flag 7 and its model 8, its sound 11, the caster's and target's impacts 14 and 15, and the instant, impact and persistent areas 23 to 25. `inspect spellvisual <spell>` prints a spell's kits, and `inspect spellmodel <text>` the spells using a model.
- **SpellVisualKit.dbc** (38 fields): its start and main animations (1, 2, in AnimationData's numbering), effects at head, chest, base, left and right hand, breath, both weapons, three specials and the world (3 to 14, into `SpellVisualEffectName.dbc`, whose 2 is the model, named `.mdx`, and 3 its size), shake 16, the sound 15, and four procedural effects at 17 to 20 with their parameters at 21 to 24 and 25 to 28.
- **Where effects go:** each place is the first attachment the model has of a list: head 11 or 18, chest 15 or 16, base 19, left hand 21 or 2, right hand 22 or 1, breath 17 or 11, the weapons 2 and 1, the specials 23 to 25, else the feet. A precast kit holds while casting, and a channel kit (or the precast) while channelling.
- **Missiles:** the model is SpellVisual 8 when 7 is set. Here it flies straight, with no arc, at Spell.dbc 47 yards a second (Fireball's is 24), from a little above the caster's middle to a little above the target's, homing on it and facing the way it goes, and plays the impact kit on arrival. With no missile or a speed of 0, the impact plays at once. The missile's sound isn't played.
- **Lasting areas** are dynamic objects, placed by a stationary position. Their look is the persistent-area kit, its models at their own size (Consecration's is 23 yards across for its 8-yard radius; scaling them by the radius was wrong).
- **Raining area models** are a kit's procedural effect 9, as player Rain of Fire's and Blizzard's areas and ticks have. Its first parameter, rounded, picks a row of `SpellVisualKitAreaModel.dbc` (an id, a model, an index) by position, the first row when out of range: 0 is `Blizzard_Impact_Base`, 1 `RainOfFire_Impact_Base`. Its second is how many a second (5 for both). By the client's description, that's scaled by `detail * 1/9 * 0.9 + 0.1` for its spell detail setting from 0 to 9; here it's 1, or 0.2 with particles off. Each frame, owed shards build up by the frame time (capped at 1/15 s) times the rate; each goes a random direction and a random fraction of the radius from the center (not spread evenly by area), tried 16.67 yards up along a line from 0.167 above the center and stopped at 95% of the way to anything in between, then dropped up to 33.3 yards to the ground. It shows after a random 0 to 510 ms and plays its model's animation once. The meteor falls in 0.8 s, when its emitters switch off.
- **Icons** are `Interface\Icons\*.blp`, 64 square. An item's is ItemDisplayInfo's column 5, a bare name. The question mark is `INV_Misc_QuestionMark`.

### What the HUD reads

- **Item tooltips** come from the item query: quality color, bonding (1 to 4), unique when max count is 1, the slot from the inventory type, the type from class and subclass, damage and speed, armor and block, stats, resistances, sockets, durability, required level, item level for weapons and armor (classes 2 and 4), spells by trigger, the quest it starts, the description and the sell price.
- **Spell tooltips** come from Spell.dbc: rank, passive, cost (a percent of base mana if set; rage and runic power are stored times 10), range ("Melee Range" by range flag 1), cast time or channelled, a cooldown when longer than 1.5 s, and the description. Aura tooltips use the aura's text (187) and the time left.
- **Floating combat text** comes from the melee report, the spell damage and heal logs and the periodic log, only when the player is the caster or target, and from miss reasons.
- **Range checks** on the bar use the enemy or friend range by what the spell aims at, measured as the server does: melee as at least 5, or 1.5 + the target's reach + 4/3; others out to the most range + 1.5 + the target's reach, and no closer than the least.
