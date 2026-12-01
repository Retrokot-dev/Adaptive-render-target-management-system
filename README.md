[English](README.md) | [Русский](README.ru.md)

# ADAPTIVE RENDER TARGET MANAGEMENT SYSTEM

*An adaptive render target management system for interactive painting in virtual reality applications.*

- **Type:** individual project
- **My role:** development of the render target management system and supporting tools for the VR application
- **Tech stack:** Unreal Engine 5
- **Platform:** PCVR

***This project is no longer maintained. Bugs are possible.***

## Description

Existing VR painting applications are usually tied to predefined static canvases or create new geometry, which is resource-intensive. The system lets the player paint on objects across the entire game map in a VR application without allocating a separate render target for every object. The number of render targets in use at the same time is strictly limited, while the other drawings are stored in a multi-level cache.

## Demo

<a href="https://youtu.be/Wga6QW7uZGU">
  <img src="img/watch-demo.svg" width="220" alt="Watch demo">
</a>

## Visual materials

| ![System functional scheme](img/scheme-en.png) |
|---|
| System functional scheme |
| ![System sequence diagram](img/flow-en.png) |
| System sequence diagram |
| ![Painting](img/painting.png) |
| Painting process |
| ![Color picker menu](img/color.png) |
| Color picker menu |

## How it works

The system has three managers: `RTPool` manages render targets during active painting, `TexPool` manages the pool of temporary textures (the active cache), and `CompressedDataMap` manages the dictionary of compressed data (the inactive cache). Mip levels are generated for the active cache, and the data of the inactive cache is compressed.

The `MemoryVisibilityManager` subsystem switches the state of objects and changes where their data is stored. The RAM storage is divided into levels depending on the player's current interaction with the object, the distance to it, and whether it is inside the camera's field of view. In addition to RAM, persistent storage is provided: a binary file on disk.

An object requests a render target from `RTPool`. If a free one is available, it is allocated immediately. Otherwise, the Least Recently Used (LRU) principle selects a render target to release: its image is saved to a temporary texture of the owner object, and then the target is either cleared or loaded with the saved data of the new object.

## Additional modules for integration into the VR application

- A spray can for painting.
- A main menu with saving and loading of progress between sessions.
- A color picker interface.
- A modification of the default UE5 player template.

## Limitations

The method depends on texel density. It works well for enclosed spaces with many small objects, but poorly for large objects: to keep the brush stroke size uniform, many textures have to be created for them.

## Requirements

- Graphics card: NVIDIA GeForce RTX 20 series / AMD Radeon RX 6000 series or newer (8 GB VRAM or more)
- Processor: Intel Core i7 / AMD Ryzen 7 of current generations or better
- RAM: 16 GB or more
- VR headset and controllers: a virtual reality headset (Meta Quest 3) connected with a high-speed USB 3.0 / USB-C cable that supports data transfer
- Operating system: Windows 10 or Windows 11
- Software: Meta Horizon Link

## Running the demo scene

Download the archive from the Releases section of this repository, unpack it, connect the VR headset in PCVR mode and run the game's executable.
