# LOW SIGNAL

An original first-person survival WebXR prototype for the Meta Quest browser and desktop browsers. The first field run focuses on stealth, sound, scarce supplies, a small amount of combat, and an objective that ends with extraction.

## Run it

The app is a static site. It imports Three.js from jsDelivr, so the browser needs an internet connection. Serve the folder from a local HTTP server for desktop play. WebXR requires HTTPS and a compatible headset browser.

To publish from this repository, enable GitHub Pages in **Settings → Pages**, select **Deploy from a branch**, and choose **main** with the **root** folder. Then open the published HTTPS address in the Quest browser and choose **Enter immersive VR**.

## Current field run

1. Search the Pump House, Glass House, and service yard for three relay cells.
2. Avoid the Ravel's sight and sound detection, throw a glass decoy, or spend bolts to stagger it.
3. Recover cloth and wire, then craft a field dressing with R.
4. Restore the ridge relay and reach the southern flood gate.

Health does not regenerate. Sprinting and gunfire make noise. The Ravel investigates noises, searches for the player, and pursues when it has a clear view.

## Controls

| Action | Desktop | Quest controllers |
| --- | --- | --- |
| Move | W A S D | Left stick |
| Look / turn | Mouse | Right stick |
| Sprint / crouch | Shift / C | Left stick click / X |
| Interact | E | Left trigger |
| Fire bolt | Click | Right trigger |
| Throw glass decoy | Q | Left grip |
| Shove nearby threat | F | Right grip |
| Use field dressing | H | On-screen touch button |
| Craft field dressing | R | On-screen touch button |

## Scope

The linked design brief describes a much larger game with a hideout, branching runs, cooperative play, competitive modes, and a larger survival match. This repository starts with one playable vertical slice so the VR movement, sensory AI, resource loop, and encounter pacing have a real foundation. Multiplayer, persistent progression, additional maps, and the other modes are not implemented yet.

LOW SIGNAL uses its own setting, enemy, environment layout, interface, and generated sound. It does not include The Last of Us characters, story, dialogue, locations, artwork, music, or proprietary assets.

