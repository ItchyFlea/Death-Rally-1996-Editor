# Death Rally Track Editor

An editor for the tracks and menu pictures of **Death Rally** (the free Windows release on Steam). It is a single HTML file that runs in your web browser. There is nothing to install.

This is an unofficial fan project. It is not affiliated with or endorsed by the game's creators or publishers. You need your own copy of the game.

**[🚀 LAUNCH THE ONLINE EDITOR](https://itchyflea.github.io/Death-Rally-1996-Editor/)**

## Contents

- [What you can change](#what-you-can-change)
- [Before you start](#before-you-start)
- [Quick start](#quick-start)
- [Which file is which track](#which-file-is-which-track)
- [The screen](#the-screen)
- [Changing how a track looks](#changing-how-a-track-looks)
- [Terrain](#terrain)
- [Start positions, pickups and spectators](#start-positions-pickups-and-spectators)
- [3D objects](#3d-objects)
- [Computer drivers](#computer-drivers)
- [Building a new route](#building-a-new-route)
- [Menu pictures](#menu-pictures)
- [Saving and exporting](#saving-and-exporting)
- [File sizes](#file-sizes)
- [Troubleshooting](#troubleshooting)
- [Known limits](#known-limits)
- [Sharing your work](#sharing-your-work)
- [Credits](#credits)

## What you can change

- Track artwork and terrain, including imported PNG images
- Start positions and directions, pickup spots and spectators
- 3D scenery: move, copy and delete pits, walls and trees
- The computer drivers' racing line, top speed and turning
- Lap zones and the finish line
- Menu pictures: track previews, race select pictures, driver faces, sponsors and dealers

## Before you start

**Back up your game files.** To find them in Steam, right-click Death Rally, choose **Manage**, then **Browse local files**. Copy `TR0.BPA` to `TR9.BPA` and `MENU.BPA` to a safe folder.

If something goes wrong, copy your backup back, or use Steam's **Verify integrity of game files**. Verifying also replaces any modified tracks you have installed.

Use an up-to-date browser. The editor has been tested in Chromium-based browsers.

## Quick start

1. Download `DeathRallyTrackEditor.html` and open it in your browser.
2. Click **Open** and choose a track, such as `TR6.BPA`.
3. Choose **Paint** and draw something on the track.
4. Click **Save project** so you can carry on later.
5. Click **Export to game**. Your browser downloads a new `TR6.BPA`.
6. Copy it into the game folder, replacing the original.
7. Start the game and race that track.

Your browser may add a number to a download, such as `TR6 (1).BPA`. Rename it to exactly `TR6.BPA` before copying it into the game.

## Which file is which track

Each file from `TR1` to `TR9` is raced in two directions. The reversed version is the same track turned 180°, with different colours. A change to the file affects both.

| File | Forward | Reversed |
|---|---|---|
| `TR0.BPA` | The Arena (final race) | none |
| `TR1.BPA` | Suburbia | West End |
| `TR2.BPA` | Downtown | Newark |
| `TR3.BPA` | Utopia | Complex |
| `TR4.BPA` | Rock Zone | Hell Mountain |
| `TR5.BPA` | Snake Alley | Desert Run |
| `TR6.BPA` | Oasis | Palm Side |
| `TR7.BPA` | Velodrome | Eidolon |
| `TR8.BPA` | Holocaust | Toxic Dump |
| `TR9.BPA` | Bogota | Borneo |

## The screen

**Top bar:** the track name, **Open**, **Undo**, **Export to game**, **Save project**, the size meter and a message line. Read the message line, as warnings appear there.

**Side panel:** the tools, followed by these settings:

| Setting | What it does |
|---|---|
| Brush size | Size of Paint, Terrain, Clone and Smooth |
| Terrain type | What the Terrain tool paints |
| Paint colour | The track's palette. Click a colour, or right-click the map to pick one up |
| Show terrain colours | Tints the map by terrain type |
| Show starts, pickups and spectators | Shows the markers |
| Show 3D scenery | Draws pits, walls, water and trees |
| Show reversed direction | Views the track as the reversed race does |
| Zoom | 1× to 6× |

**Undo** goes back up to 20 steps. There is no redo.

## Changing how a track looks

### Paint

Draws on the flat track picture with the chosen colour. Only the track's own palette is available.

### Clone

Copies both artwork and terrain. Shift-click the thing you want to copy, then paint where it should go. It copies the track picture, not imported layers.

### Import an image

Choose a file under **Import an image**. PNG is best because it supports transparency. Images can be up to 2048 pixels wide or tall.

The image becomes a **layer**. With **Move layer** selected, drag it into place. Under the layer list you can:

- change its size (5% to 400%)
- rotate it in 90° steps
- give the area under it a terrain type, for example to make a tank solid
- remove it

Imported colours are matched to the nearest ones in the palette, so bright or unusual colours will shift. A full-size image can replace the whole track picture.

Layers stay movable in the editor and in project files. They are merged into the picture only in the exported game file. Painting goes underneath layers.

### Smooth

Removes fine speckle, including on imported layers, which makes the file smaller. Resizing or rotating a layer resets its smoothing.

## Terrain

The terrain layer decides how cars behave. The picture is only what you see, so **paint both**. A rock with no solid terrain can be driven through.

| Type | Effect |
|---|---|
| Road | Normal driving |
| Solid | Stops cars |
| Turbo | Speeds cars up while they touch it. Make long strips, as short patches are hard to notice |
| Rough (5) | A different surface value. Exact effect not confirmed |
| Very slow (6) | Slows cars strongly |
| Slightly slow (7) | Slows cars a little |
| Spin (13) | Pushes cars off course |

Solid and Turbo have been confirmed in the game. The other descriptions come from community research and have not all been tested.

## Start positions, pickups and spectators

Choose **Objects**.

| Marker | Meaning | Number per track |
|---|---|---|
| Green circle | Start position. Drag its pointer to turn the car | 4 |
| Blue square | Pickup spot. A powerup may appear here | 16 |
| Pink circle | Spectator | 20 |

Drag markers to move them. You cannot add or remove any. Your own car uses one of the four start positions.

Spectators on the road will be run over very quickly. Put them beside the road if you want a crowd.

## 3D objects

Choose **3D objects**, then click a pit, wall or tree. Drag to move it, or use **Copy** and **Delete**.

- 3D scenery is only drawing. Cars are stopped by the terrain layer, so move the solid terrain too.
- Anything painted underneath scenery is hidden in the game.
- Shadows stay where they were.
- The editor draws each object as seen from directly above. In a race, perspective shifts them a little.

## Computer drivers

### AI line

Choose **AI line** to see the line the computer drivers follow, with arrows showing the direction.

- Drag a dot to bend the line.
- Click the line to add a dot.
- Right-click or Shift-click a dot to delete it.
- **Reset line** returns to the line in the file you opened.
- **Drivers stay on my line when boosting** keeps them on your line during turbo too.

The drivers only look a short way ahead and do not see obstacles, so steer your line around them.

One line covers both forward and reversed races.

### Finish line and lap zones

The game counts a lap when a car passes through numbered zones in order. The finish line is where the last zone begins.

- Drag the **white square** beside the chequered bar to move the finish line. Zones are re-cut when you let go.
- **Re-cut zones along my line** rebuilds the zones after you change the route.
- **Line cars up behind the finish** places all four cars just before the line, facing forwards.

The chequered bar is only an editor marker. Paint or import a start line that players can see, and paint over the old one.

Speed, turning and lane settings are carried to the new zones by position. Check them after a large change.

### AI speed

Choose **AI speed** and click a zone.

- **Top speed** limits how fast computer drivers go there (1.00 is normal).
- **Turning** changes how sharply they turn there.
- **Use for all zones** copies both to every zone.

These do not affect your own car. Zones slowed below normal show in red.

## Building a new route

1. Turn on **Show 3D scenery**.
2. With **3D objects**, move or delete anything in the way.
3. Paint the new road, then paint its **Road** terrain.
4. Paint **Solid** terrain where cars should be stopped, including across the old route.
5. With **AI line**, drag the line along the new route.
6. Click **Re-cut zones along my line**.
7. Drag the finish line where you want it, then click **Line cars up behind the finish**.
8. Move pickups and spectators with **Objects**.
9. Save the project, export, and drive a full race. Check that every lap counts.

If the editor warns that your line misses or jumps zones, fix the line and re-cut before exporting.

## Menu pictures

Click **Open** and choose `MENU.BPA`. Use the list in the top bar to pick a picture:

- **Track previews:** the 3D track models, 19 in all
- **Race select pictures:** the small pictures used to choose a race, plus the two selection buttons
- **Driver faces:** 20 drivers and the player helmet
- **Sponsors and dealers**

Paint, Clone, Smooth and Import work as they do on tracks.

`MENU.BPA` has no spare space, so most changes need some smoothing when you export. Small edits work best. Faces appear on several screens, so check them in the game.

## Saving and exporting

| Button | Creates | Use it to |
|---|---|---|
| Save project | A `.drproj` file | Keep working later. Layers stay movable |
| Export to game | A `.BPA` file | Play your changes |

- Open a project with the same **Open** button.
- Save projects often. Undo history is not stored in them.
- Each project holds one track, or one `MENU.BPA`.
- Changes since your last project save are lost if you close the page. If you open another file, the editor warns you first; open it again to continue.
- Browsers put downloads in your Downloads folder and may number repeats, so check you are using the newest.

## File sizes

The game expects every `.BPA` file to be **exactly its original size** and will not start properly otherwise. The editor handles this:

- If your changes are smaller, it pads the file.
- If they are larger, the meter and message tell you, and **Export to game** smooths a temporary copy until it fits. Your working picture is not changed.
- It smooths untouched areas first, and your own artwork only if it must.
- If it reports heavy smoothing, check the result in the game.

Always start from an original game file or one exported by this editor.

## Troubleshooting

| Problem | What to try |
|---|---|
| The game crashes on launch | Restore your backup. Check the file is exactly the same size as the original |
| "Couldn't open that file" | Choose `TR0.BPA` to `TR9.BPA`, `MENU.BPA` or a `.drproj` file |
| My change doesn't appear | Check the file name, and that you replaced the file in the game folder |
| Laps don't count | Re-cut the zones, and check the line runs the whole loop |
| I drive through a wall | Paint Solid terrain under it |
| Computer drivers hit things | Bend the AI line around them |
| Export says there is too much detail | Shrink or remove imports, or delete some copied 3D objects |

## Known limits

- You cannot change a track's width or height.
- 3D objects cannot be reshaped, and new shapes cannot be created (only copied).
- Shadows cannot be edited.
- Pickups and spectators cannot be added or removed.
- Sprites such as cars cannot be edited.
- Not every combination of changes has been tested in the game. Keep backups.

## Sharing your work

Exported `.BPA` files and `.drproj` project files **contain the game's own data**. Do not upload them, original game files or extracted graphics to this repository. Share them only with people who have the game, and respect the rights of the game's owners.

## Credits

**Michael (ItchyFlea)**: project creator. Came up with the idea, directed the features, supplied screenshots and research links, and tested the results in the game.

**Claude** (AI model by Anthropic): worked out the file formats alongside the sources below, and wrote the editor and this guide.

With thanks to:

- **Enrique Somolinos** and the [DreeRally](https://github.com/enriquesomolinos/DreeRally) project, whose [wiki](https://github.com/enriquesomolinos/DreeRally/wiki) documents the track files.
- **urxp (Neomalius)** and [dRally](https://github.com/urxp/dRally), whose source code showed how the game reads 3D scenery, AI lines, lap zones, track names and file sizes.
- The contributors to ModdingWiki: [Death Rally](https://moddingwiki.shikadi.net/wiki/Death_Rally) and [Death Rally Level Format](https://moddingwiki.shikadi.net/wiki/Death_Rally_Level_Format).
- **Sebastiaan Jansen (Thandor)** for [his article](https://thandor.net/article/8), and commenter **Simo**, whose note about keeping the archive size helped.

Death Rally was made by Remedy Entertainment and originally published by Apogee. All game content belongs to its owners.

### dRally licence

Parts of the editor's handling of game data follow dRally, which is released under this licence:

```
MIT License

Copyright (c) 2019 Neomalius (urxp)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

```
