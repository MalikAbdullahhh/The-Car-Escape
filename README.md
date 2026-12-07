# The Car Escape: 3D Horror Game in Unity (C# Source Code)

**The Car Escape** is a first-person 3D horror escape game made in Unity with C#. You explore a dark, foggy map by torchlight, find a key, open a gate, pull a lever and refuel a car while trigger-based jumpscares fire around you, then drive off to escape. This repository publishes the game's C# gameplay scripts.

> Built by [Abdullah Malik](https://abdullahmalik.work) · [Fluxwright](https://www.fluxwright.co)

---

## What is in this repository?

This repo contains the **`Assets/Scripts`** folder of the Unity project: 22 C# `MonoBehaviour` scripts for player movement, camera control, menus, objectives and jumpscare triggers. Scenes, models, audio and other assets are not included, so it is best used as a **reference for Unity horror game scripting** (trigger colliders, scripted events, objective chains) rather than as a ready-to-open project.

| Folder | Scripts | What they do |
| --- | --- | --- |
| `Assets/Scripts/Player` | `PlayerMovement.cs`, `PlayerCam.cs` | Rigidbody-based WASD movement with ground check and drag; mouse-look first-person camera |
| `Assets/Scripts` | `CameraController.cs` (`CameraSwitcher`), `MainMenu.cs`, `PauseMenu.cs`, `deerDestroy.cs` | Cycle cameras with **C**; main menu scene loading; **Esc** pause menu with `Time.timeScale` |
| `Assets/Scripts/Triggers` | 16 trigger scripts | Objectives (key, gate, lever, gas, drive off) and jumpscares (deer, tree, dumpster, woman peek, baby laugh, demonic scream and more) |

---

## Gameplay overview

You are trapped in a cursed, eerie landscape with only a torchlight to guide you. Strange noises echo through the foggy woods and shadows move. The only goal: **find what the car needs and escape the map before it is too late**.

### Features

- **First-person horror exploration** with Rigidbody movement and mouse look.
- **Camera switching**: press **C** to cycle through the scene's cameras (`CameraSwitcher`).
- **Objective chain**: pick up the key, open the gate, pull the lever, collect the gas can, then drive off. Each step enables the next trigger.
- **Trigger-based jumpscares**: `OnTriggerEnter` colliders activate scripted scares, animations and sounds (deer, tree, dumpster, woman, baby laugh, demonic scream).
- **Contextual prompts**: on-screen hints appear when the player enters an interaction zone and hide when they leave.
- **Main menu and pause menu**: the menu loads the game scene via `SceneManager`; Esc freezes time with `Time.timeScale`.
- **Atmosphere** built from fog, lighting and ambient looping audio.

---

## How to play (controls from the scripts)

| Key | Action |
| --- | --- |
| **W A S D** | Move |
| **Mouse** | Look around |
| **C** | Switch camera |
| **K** | Pick up the key |
| **G** | Open the gate |
| **L** | Pull the lever |
| **E** | Pick up the gas can |
| **D** (at the car) | Drive off and escape |
| **Esc** | Pause / resume |

---

## How it works

1. Each interactable area is a GameObject with a **trigger collider**. When the object named `PlayerCapsule` enters, the script sets an `inCollider` flag and shows a prompt.
2. In `Update()`, if the player is inside the zone and presses the interaction key, the script plays audio, hides the prompt, disables its own collider and **activates the next trigger or jumpscare object**.
3. Jumpscare triggers enable a hidden scare object (and its animation/audio) the moment the player walks through.
4. Until the gas can is collected, the car zone shows a "need gas" prompt (`NeedGasTrigger`). Picking up the gas enables `DriveOffTrigger`; pressing **D** there plays the `GameEnd` animation and closes the game after six seconds.

---

## Tech stack

- **Unity** (2022 or newer recommended)
- **C#** `MonoBehaviour` scripts
- Unity **Animator** for character and scripted-event animation
- Unity **AudioSource** for ambient loops and jumpscare stingers
- Unity **SceneManager** for loading the game from the main menu

---

## Getting started

1. Create (or open) a Unity 3D project.
2. Copy `Assets/Scripts` into your project's `Assets` folder.
3. Add a player capsule named **`PlayerCapsule`** with a `Rigidbody` and `PlayerMovement`; add a camera with `PlayerCam`.
4. Create trigger colliders (`Is Trigger` enabled) and attach the trigger scripts, then wire up their public fields (prompt text, next trigger, scare object, audio) in the Inspector.
5. Press Play.

---

## FAQ

**What is The Car Escape?**
A first-person 3D horror escape game built in Unity with C#. The player explores a haunted map, completes objectives (key, gate, lever, gas) and escapes by car while scripted jumpscares trigger along the way.

**Is the full Unity project included?**
No. This repository contains the C# gameplay scripts (`Assets/Scripts`) only. Scenes, models and audio are not included.

**How are the jumpscares triggered in Unity?**
Each scare is a trigger collider with a script. `OnTriggerEnter` checks for the player and activates the hidden scare object, its animation and its sound.

**How do I switch between cameras?**
Press **C**. `CameraSwitcher` keeps an array of cameras and enables only the active one.

**Can I use these scripts in my own Unity horror game?**
Yes, they are plain C# `MonoBehaviour` scripts. Attach them to GameObjects with trigger colliders and assign the public fields in the Inspector.

**Who made The Car Escape?**
[Abdullah Malik](https://abdullahmalik.work), a full-stack and AI developer and product designer, who also runs the digital studio [Fluxwright](https://www.fluxwright.co).

---

## Built by

**[Abdullah Malik](https://abdullahmalik.work)** · [Fluxwright](https://www.fluxwright.co) · [GitHub](https://github.com/MalikAbdullahhh) · [LinkedIn](https://www.linkedin.com/in/abdullahmalik7/)
