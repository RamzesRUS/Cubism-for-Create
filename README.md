🌐 **English** | [Russian](README_RU.md)

# Cubism for Create (unofficial port for 1.21.1 NeoForge) - v1.0.0

An unofficial backport of the cubic planetary world mod **Cubism 0.5.1-beta** to **Minecraft 1.21.1 (NeoForge 21.1.268 / Java 21)**.

## Credits & Acknowledgements
* This port could not exist without the original mod **Cubism 0.5.1 beta** by **Coolpick** ([https://curseforge.com](https://www.curseforge.com/minecraft/mc-mods/cubism))
* Special thanks as well to **SAED2906** for the first port of the original **Cubism 0.4** to 1.21.1 ([https://curseforge.com](https://www.curseforge.com/minecraft/mc-mods/cubism))
* I also cannot fail to mention the **Gemini models** (**two orchestrator-executors** and countless coders that I swapped out after every single request to fix the code), who somehow pulled off this colossal amount of work on a measly Google AI Pro subscription...

## What Works in v1.0.0
* **World Generation & Physics:** Seamless gravity with smooth camera rotation across 90° cube edges.
* **Cross-Seam Visibility:** See-through rendering of neighboring faces, mobs, and block entities across seams (partially).
* **Dimensions:** The Nether has also been reworked for Cubism, while the End remains vanilla (for now).
* **Lighting:** True night on the shadow face (hostile mobs do not burn under the moon and only start catching fire at dawn), plus a smooth shading gradient on 3D clouds.
* **Optimization:** Pregen defaults to Off, memoization of DensityFunctions (NoiseChunk), pinning Y = surfaceY in FlatCache/Cache2D, filtering server chunk tickets (SeamTrackingView), and asynchronous LegLanding.
## Known Issues / Needs Polish in v1.0.0 (Non-Critical Bugs)
* **World Generation:** Voids and sinkholes can appear in the open ocean due to a deep-rooted generation bug. It might hurt the immersion a bit, but should not seriously affect beating the game.
* **Nether Chunk Degradation:** Some previously loaded Nether chunks may start turning into "phantom" chunks (becoming transparent without reloading, even though they were loaded earlier). A fix was applied, though I cannot promise the bug is 100% gone.
* **Edge Smoothing:** Seams between two faces of the cube world can look sharp and jagged in Pocket/Tiny world sizes (well, try bending a mountain smoothly into an ocean yourself when your entire world is only 100 blocks wide!)

## System Requirements
* **Minecraft:** 1.21.1
* **Mod Loader:** NeoForge 21.1.268+
* **Java:** Java 21 (Temurin / Adoptium)
* **RAM:** 4–6 GB allocated is recommended
* **Disk Space (ROM):** the mod takes up around 200 MB
## Officially Tested Hardware
* **Machenike S15 Pulsar S:** CPU: Intel i5-12450H; RAM: 16 GB; GPU: RTX 4050 Laptop (VRAM 8 GB); Power Saver mode — 30–50 FPS, Performance mode — 90–130 FPS.

## Roadmap
* **v1.0.0 (Current Release):** Base port of Cubism 0.5.1 to MC 1.21.1 (NeoForge).
* **v1.5.0:** Partial compatibility with Embeddium and Oculus, plus possible attempts with Iris (shaders). Minor attempts to fix v1.0.0 bugs.
* **v2.0.0 (Graphics & Optimization):** Full compatibility with Embeddium and Oculus, and possibly Iris (shaders). Potential fixes for remaining v1.0.0–v1.5.0 bugs.
* **v2.5.0:** Partial support for Create mods, plus potential fixes for earlier bugs.
* **v3.0.0 (Contraptions & Airships):** Integration with Create and Create Aeronautics / Valkyrien Skies 2. Maybe I will even fix the bugs by then.
* **v3.5.0 – 4.0.0:** Bug fixes. Officially. Maybe.
* **v5.0.0+:** Adding something brand new...
**The roadmap is subject to change!**

## Download
* Check the tags in the "Releases" tab
