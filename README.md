# Unitree Go2 Air Control (Keyboard) – keyboard control for the Go2 Air robot dog

Control a **Unitree Go2 robot dog** (quadruped) from your laptop keyboard over Wi-Fi, with a safety mode that limits which actions can be sent. Every action has an editable key (e.g. `4` = Shake Hands, `l` = head light on).

![Demo: actions sent from the laptop menu to the Go2](Go2Robotdog_Demo.gif)

![How it works: a single key (2) is checked against the safety mode and sent over Wi-Fi as a virtual R1+B press, so the Go2 sits down; a sequence (2 4 6 l ll) runs Sit Down, an automatic stand-up, Shake Hands, Love, light on and light off](docs/how_it_works.png)

Actions are sent as *virtual remote-control button presses* (the `rt/wirelesscontroller` WebRTC topic). This is the same message the Unitree app sends when a remote is used, so it needs no jailbreak and no SDK/EDU access. Connection is handled by [unitree_webrtc_connect](https://github.com/legion1581/unitree_webrtc_connect). The controller message format comes from [legion1581/unitree_ui – remote-control.md](https://github.com/legion1581/unitree_ui/blob/main/docs/remote-control.md).

> **Tested on:** Go2 Air, firmware < 1.1.12, macOS, over the local Wi-Fi network (STA mode). Other models and firmware versions are untested. Firmware ≥ 1.1.15 needs a per-device AES key (see the library README).

## Default keys

![Default keys by safety class](docs/default_keys.png)

| Key | Action | Buttons | Mode class |
|---|---|---|---|
| `0` | **Damping – soft emergency stop** | L2+B | always allowed |
| `1` | Reset / Stand up from a fall | L2+X | always allowed |
| `2` | Sit Down | R1+B | stationary |
| `3` | Stretch | R2+A | stationary |
| `4` | Shake Hands | R2+B | stationary |
| `5` | Greet | L1+A | stationary |
| `6` | Love | R2+Y | stationary |
| `p` | Locking Posture / prone | L2+A | stationary |
| `pounce`, `jump`, `dance` | Pounce, Jump Forward, Dance | R1+X, R1+A, L1+B | move |
| `walk`, `walk2`, `run` | Walking mode, keep walking (double tap), running mode | Start, Start ×2, L2+Start | move |
| `stairs1`, `stairs2`, `endurance` | Stair modes 1/2, endurance mode | Right+Start, Left+Start, L1+Select | move |
| `l` | Head light ON (light API) | – | freeze |
| `ll` | Head light OFF (light API) | – | freeze |
| `lll` | Searchlight switch | L2+Select | freeze |
| `+` | Obstacle avoidance ON | X | freeze |
| `-` | Obstacle avoidance OFF (long press) | Y | freeze |
| `b` | Buzzer switch (3 taps) | F1 | freeze |

Move-class actions use whole words on purpose, so they are not triggered by a typo. *Standing Mode* (Select) is commented out because it had no visible effect in testing.

**Changing keys:** the key is the first field of each row in `ACTIONS` (master values block). Any text without spaces or commas works, except the menu commands `m`, `q` and `t`. The script checks at start-up that keys are unique.

### What the actions look like

Rendered in a MuJoCo digital twin of the Go2 from joint motions recorded on a real Go2 Air. Actions marked "not mapped" can be added to this script's mapping (same remote button combos).

<table>
<tr><td align="center"><img src="docs/actions/damping.gif" height="120" alt="Damping (soft e-stop)"><br><code>0</code> Damping (soft e-stop)</td><td align="center"><img src="docs/actions/stand_up.gif" height="120" alt="Stand up / reset"><br><code>1</code> Stand up / reset</td><td align="center"><img src="docs/actions/sit_down.gif" height="120" alt="Sit Down"><br><code>2</code> Sit Down</td><td align="center"><img src="docs/actions/stretch.gif" height="120" alt="Stretch"><br><code>3</code> Stretch</td></tr>
<tr><td align="center"><img src="docs/actions/shake_hands.gif" height="120" alt="Shake Hands"><br><code>4</code> Shake Hands</td><td align="center"><img src="docs/actions/greet.gif" height="120" alt="Greet"><br><code>5</code> Greet</td><td align="center"><img src="docs/actions/love.gif" height="120" alt="Love"><br><code>6</code> Love</td><td align="center"><img src="docs/actions/lock_posture.gif" height="120" alt="Locking posture"><br><code>p</code> Locking posture</td></tr>
<tr><td align="center"><img src="docs/actions/pounce.gif" height="120" alt="Pounce"><br><code>pounce</code> Pounce</td><td align="center"><img src="docs/actions/jump_forward.gif" height="120" alt="Jump Forward"><br><code>jump</code> Jump Forward</td><td align="center"><img src="docs/actions/dance.gif" height="120" alt="Dance"><br><code>dance</code> Dance</td></tr>
</table>

## Safety modes

![Safety modes: move includes stationary includes freeze; 0 and 1 work in every mode](docs/safety_modes.png)

| Mode | What can be sent |
|---|---|
| `move` | Everything, including jumping, dancing and walking/running/stair modes (each asks for an extra `yes`) |
| `stationary` (default) | Moves in place: the stationary rows above, plus everything in `freeze` (below) |
| `freeze` | No body motion: head light, searchlight, obstacle avoidance on/off, buzzer |

- **`0` = Damping is allowed in every mode.** It makes the dog lower itself and go limp.
- **`1` = Reset / Stand up from a fall is also allowed in every mode**, including `freeze`, so the dog can always be brought back to standing. Note that this one does move the body.
- Each mode has to be approved by typing `yes`. `m` changes the mode and `q` quits.

## Using the menu

- **One action:** type its key, e.g. `4`.
- **Sequences:** type several keys separated by spaces or commas, e.g. `1 4 2 6`. The whole sequence is checked first: if any key is unknown or blocked in the current mode, nothing is sent. You confirm the sequence with `yes`, and after each action the script waits that action's `duration_s` before starting the next. Ctrl+C aborts.
- **Held postures:** Sit Down and Locking Posture keep the dog in that posture. In a sequence, the stand-up action from `RETURN_ACTION` (default: Reset / Stand up from a fall, L2+X) is inserted automatically after them.
- **Timing one action:** `t KEY` (e.g. `t 4`) sends the action and measures how long the dog takes until you press Enter, so you can set its `duration_s`.
- On exit or Ctrl+C, the script sends neutral frames (no buttons) before it disconnects.
- Every message sent is logged with timestamps to `logs/` (git-ignored).

## Setup

```bash
brew install portaudio        # macOS only; needed by a dependency of the library
pip install -r requirements.txt
python3 go2_keyboard.py
```

Put the robot and the laptop on the same Wi-Fi network and **close the Unitree app**, because the robot accepts only one WebRTC client at a time. The script finds the robot automatically. If that fails, set `ROBOT_IP` or `SERIAL_NUMBER` in the master values at the top of the script.

## Configuration

Everything is set in the **MASTER VALUES** block at the top of `go2_keyboard.py`: connection, default mode, press and tap durations, sequence options, and the action table `(key, label, buttons, mode class, how, duration_s)`. `duration_s` is set from `MEASURED_FINISH_S`: the time from the button press until the dog stopped moving, measured on a Go2 Air (2 recordings per action, 20 Hz body state). Dance is provisional (15 s; the 12 s recording ended mid-dance). Unlisted actions keep the estimate in the table.

## Author

Emma L. D. Lieker, 2026-12-03, version 1.1.0

## License and citation

[MIT](LICENSE). If you use this in your work, please cite it using [CITATION.cff](CITATION.cff) (GitHub's "Cite this repository" button).

## ⚠️ Disclaimer

Use at your own risk. Always keep a clear area around the robot and keep the physical remote in hand as an independent stop. This project is not affiliated with Unitree Robotics.
