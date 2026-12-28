# Dead Load

A third-person boss fight on a rainy dock. You are Ines Marrow, the only one who got out of Pier 9. Ballast, the old crane foreman, is still there, still reading safety announcements, and still clearing the floor. Dodge his press, climb him, blow his armor off, then drop forty tonnes on his head.

**Play it here: [tinytrex02.github.io/dead-load](https://tinytrex02.github.io/dead-load/)**. Runs in a current desktop or phone browser with WebGL 2. Nothing to install. Contains graphic gore.

![Ines faces Ballast on the wet pier as he raises his press over her and a warning square lights the ground](docs/screenshot.jpg)

| | |
|---|---|
| ![Ines hangs from the machine's shoulder while his press is stuck in the ground](docs/grapple.jpg) **Hook** <br> When he gets stuck, grapple up and plant a charge. | ![Sparks fly as the chest armor tears off and exposes the furnace](docs/armor.jpg) **Blow it** <br> Six charges strip his armor. |
| ![Ines shields herself as the spiked press comes down](docs/press.jpg) **The press** <br> One hit from this ends the run. | ![Ines stands in front of the fallen forty tonne block with wreckage under it](docs/floor-clear.jpg) **Floor clear** <br> Lure him under the crane and drop the load. |

## Controls

| Action | Keyboard and mouse | Phone |
|---|---|---|
| Move | WASD or arrow keys | Left stick |
| Roll | Space | Roll |
| Hook, then detonate | E or click | Hook |
| Pause | P or Escape | |
| Start or skip the intro | Enter | Tap the start button, then Roll or Hook to skip |

## How it works

- **Bait:** the press follows you, then locks when the square turns red. Roll late and it sticks in the ground.
- **Hook:** the marker shows where to grapple and how long you have.
- **Escalation:** he adds a claw swing, a charge and a shockwave as he loses armor. If he charges into the containers, he is stunned.
- **Health:** the claw, charge and shockwave take one of your three bars. The press kills at once.
- **Retry:** armor you have blown off stays off after a death.
- **Your song:** choose an audio file on the title screen and it plays when someone gets crushed. It stays in your browser and is not uploaded.

## Run locally

Needs Python 3 for the local server, and an internet connection for three.js and the font.

```bash
git clone https://github.com/TinyTrex02/dead-load.git
cd dead-load
git checkout feat/play-page
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Code

| File | Purpose |
|---|---|
| `index.html` | Dead Load: models, textures, animation, fight, camera and sound |
| `five-ton-tango/index.html` | Five Ton Tango, a small 2D dodge game with its own characters |
| `docs/` | Pictures for this page |

## Credits

Built with [three.js](https://threejs.org). Type is [Saira Condensed](https://fonts.google.com/specimen/Saira+Condensed). Models, textures and sound effects are generated in code.
