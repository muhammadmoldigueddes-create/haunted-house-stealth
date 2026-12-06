# Haunted House – 3D Stealth Game (Unity)

A small 3D stealth game: sneak past the ghost, reach the exit, don't get caught.
I built it by following the Unity Learn tutorial **"3D Stealth Game: Haunted House"**, then designed my **own version of the level in Blender** from the individual `.fbx` pieces and brought it back into Unity as a prefab.

> Unity 2022.3.8f1 · URP · C# · Cinemachine · Input System · UI Toolkit · Blender

![Gameplay](docs/gameplay.gif)

*Gameplay of the finished tutorial level: sneak past the ghosts and their light cones.*

## Play it

Download `haunted-house-windows.zip` from the **Releases** page, unzip, run `haunted house.exe`.

## My level (Blender)

I did not copy the tutorial's level. I designed my own layout in Blender from the individual `.fbx` pieces: new rooms, corridors and furniture placement.

![My level in Blender](docs/blender-level.png)

## How it works

| Script | What it does |
|---|---|
| `PlayerMovement` | Reads a 2D `InputAction` (Input System), moves and rotates the player with a `Rigidbody` in `FixedUpdate`, sets the `IsWalking` animation bool. |
| `WaypointPatrol` | The ghost walks between a list of waypoints, looks at the next one, and loops back to the first. |
| `Observer` | A trigger zone in front of the ghost. If the player is inside it, a **raycast** checks that nothing blocks the line of sight. If the ray hits the player, they are caught. |
| `GameEnding` | Win and lose screens (UI Toolkit). Fades the screen in, plays a sound, then quits (win) or reloads the scene (caught). |

Game flow: player moves → ghost patrols → `Observer` raycast sees player → `GameEnding.CaughtPlayer()` → fade → restart.

## My part

- Followed the tutorial and got it running on the Input System and UI Toolkit versions
- Built the level layout myself in Blender (environment design) and imported it into Unity as a prefab
- Made a Windows build

## Repo content

```
Assets/Scripts/      the four game scripts
Packages/            package versions (manifest.json)
ProjectSettings/     Unity project settings
```
The art, models and sounds are **not** in this repo (Unity Technologies assets, not mine to share). To see the game, use the Release build.

## Credits

Tutorial, assets and base scripts: Unity Technologies (Unity Learn). The scripts here follow the lessons of that tutorial.
