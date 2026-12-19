# Cheeky Elf

A mixed reality hide-and-seek game for the Meta Quest 3, in one web page.

An elf hides somewhere in your room. Find him, poke him in the tummy with your finger, and he giggles and scampers off to hide again.

**Play:** https://l904tech.github.io/ElfOnAShelf/

- **Quest 3:** run Space Setup for the room first, so he knows where the furniture is. Open the address in the headset browser and press "Enter mixed reality". Hands or controllers both work.
- **Phone or computer:** press "Play on this screen". Drag to look, tap the floor to walk, tap his tummy to poke.

Everything is in `index.html`. It loads three.js and three-mesh-bvh from jsDelivr, and there is no build step. The room scan is used only in the headset and is not sent anywhere.
