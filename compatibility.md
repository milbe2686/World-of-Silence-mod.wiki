### Mod Compatibility

This page lists known compatibilities, built-in integrations, and known conflicts with other Minecraft mods. 

### ✅ Fully Supported & Integrated

The most mods shout work flawlessly with our mod, but some work save : 

* **[JEI]** – All custom crafting recipes and items are fully visible and searchable in these item managers.
* **[Cloth Config API]** – Used to fully customize mod behavior directly through an in-game config menu.
* **[Sodium / Embeddium]** – Our custom block models and visual effects are fully optimized for modern rendering engines.

### ⚠️ Compatible with Tweaks / Special Settings

These mods can be used together, but require specific configurations or versions: 

* **[OptiFine]** – *Not recommended.* May cause visual glitches with our custom animations. If you experience crashes, please turn off "Fast Render" in OptiFine's video settings, or switch to Sodium/Embeddium.
* **[Mod Name B]** – Ensure you are using version X.Y.Z or higher, as older versions cause a data fixup error on server startup.

### ❌ Known Incompatibilities

The following mods are **not compatible** and will cause crashes or breaking glitches. Do not run them at the same time: 

* **[Mod Name C]** – Overwrites the same rendering engine injection, leading to a hard crash (Mixin Transformation Exception) on startup.
* **[Mod Name D]** – Corrupts the custom world generation settings of our mod.

### 🔍 Found a Conflict?

If you discovered a conflict with a mod not listed here: 

1. Try to reproduce the crash with *only* our mod and the conflicting mod installed.
2. Grab the crash log and report it on our **[[Bug Reporting Page](https://github.com/milbe2686/World-of-Silence-mod/wiki/bug-reporting)](bug-reporting)** so we can look into creating a compatibility patch!