## Basic Workflow

1. Art developed as svg in inkscape, 
2. export to desired subdir in `/android/assets/textures/unpacked`.
3. run `TexPacker.java` to build texture atlas
4. done! When using the sprite in code, the spriteComponent will get the sprite from the atlas using the filename as a lookup key.