# Braille Tutor (BRAILLEARN)

A low-cost device for learning Braille by touch. Six servo-driven pins form a Braille character, the learner answers on six buttons laid out like the cell, and a browser app checks every dot, speaks instructions and chooses what to practise next.

**[Live demo](https://braille-steel.vercel.app)** | **[Video](https://youtu.be/glY3Zs2khNY)**

<img width="1079" height="719" alt="Braille Tutor project photo" src="https://github.com/user-attachments/assets/5fe5678e-e101-4791-b608-d1aaa672c734" />

You can try the demo without any hardware: click the on-screen dots or press keys `1` to `6`. Connecting the board needs desktop Chrome or Edge, because the app uses the Web Serial API.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Hardware](#hardware)
- [Upload the firmware](#upload-the-firmware)
- [Using the app](#using-the-app)
- [Calibration](#calibration)
- [Serial protocol](#serial-protocol)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Lessons learned](#lessons-learned)
- [License and credits](#license-and-credits)

## Features

- **Tactile six-dot cell** with one SG90 servo per dot.
- **Dot-by-dot checking** that reports exactly which dot was wrong.
- **Practice mode**, where the pins show the pattern, and **Test mode**, where the learner recalls it.
- **Three curricula:** 26 letters, 10 digits and 15 contractions.
- **Weighted symbol selection** based on the results of the current session.
- **Calibration wizard** for buttons or servos wired in a different order.
- **Audio feedback** from recorded clips, browser speech, tones and the buzzer.
- **Works without hardware** for on-screen practice.

## How it works

```mermaid
flowchart LR
    L[Learner] -->|feels pins, presses buttons| U[Arduino Uno]
    U --> S[6 servos]
    U --> F[LED and buzzer]
    U <-->|JSON over USB, 9600 baud| B[Browser app]
    B --> T[Symbol selection and progress]
    B --> A[Recorded audio and speech]
```

1. The app picks a symbol and sends its dots to the board.
2. In Practice mode the board raises the matching pins, one servo at a time.
3. The learner presses the matching buttons in any order.
4. The board and the app each check the press. A wrong dot clears progress on that symbol.
5. When the pattern is complete, the app records the result and picks the next symbol.

<p align="center"><img src="docs/images/cell-cutaway.png" width="100%" alt="Cutaway of the six-dot cell showing the letter W. Pins 2, 4, 5 and 6 stand above the cover and pins 1 and 3 sit flush. Under the cover, each pin rests on the horn of its own SG90 servo. A side view shows the horn swinging 50 degrees to lift a pin, with the servo angles for down and up: dots 1 to 3, 0 and 50; dot 4, 70 and 20; dots 5 and 6, 80 and 30." /></p>

The cell with W raised (dots 2, 4, 5 and 6). Schematic: the angles come from the firmware, but the layout and proportions are not measured from the prototype.

The app keeps the learning state, so on-screen practice continues if the board disconnects.

### Choosing the next symbol

Each symbol has a weight, and the next one is drawn at random in proportion to it:

| Symbol | Weight |
|--------|--------|
| Not solved or missed yet | `3` |
| Already solved | `4 * (1 - accuracy)^1.5 + 0.5` |

<p align="center"><img src="docs/images/selection-weight.png" width="100%" alt="Line chart of draw weight against accuracy. The formula for a solved symbol falls from 4.5 at 0% accuracy to 0.5 at 100%. A dashed line marks weight 3 for a symbol with no record. Every solved symbol today sits at 100% and 0.5, so a symbol with no record is 6 times likelier to be drawn." /></p>

Computed from the selection code. Accuracy is always 100% today, so only the two marked points are in use, not the rest of the curve.

**Practice weak** picks from the three weakest symbols below 70% accuracy, and uses the normal selection if there are none. See [Known limitations](#known-limitations) for how accuracy is counted today.

### Tech stack

| Part | Technology |
|------|------------|
| Web app | TypeScript, HTML and CSS, built with Vite |
| Animation | lottie-web |
| Audio | WAV and MP3 clips, Web Speech API, Web Audio API |
| Board link | Web Serial API, with `web-serial-polyfill` |
| Firmware | Arduino C++ with the `Servo` library |

## Quick start

You need Node.js 20.19 or newer in the 20.x line, or 22.12 or newer.

```bash
git clone https://github.com/Darshcmd/Braille.git
cd Braille
npm install
npm run dev
```

Open http://localhost:5173 in desktop Chrome or Edge. The audio files are already in `public/`, so there is nothing to copy.

| Command | What it does |
|---------|--------------|
| `npm run dev` | Starts the development server |
| `npm run build` | Type-checks and builds into `dist/` |
| `npm run preview` | Serves the production build at http://localhost:4173 |

## Hardware

### Parts

| Part | Quantity | Notes |
|------|----------|-------|
| Arduino Uno | 1 | Or a compatible ATmega328P board |
| SG90 micro servo | 6 | One per dot |
| Push button | 6 | Momentary, normally open |
| LED and 220 ohm resistor | 1 each | Flashes on a wrong dot |
| Piezo buzzer | 1 | Passive preferred, since the firmware plays different pitches |
| 5 V, 3 A supply | 1 | For the servos |
| USB data cable | 1 | Not charge-only |
| Pins, breadboard, wires, enclosure | - | One pin per servo horn |

### Wiring

The cell uses standard Braille numbering:

```
1 4
2 5
3 6
```

| Dot | Servo pin | Raised angle | Lowered angle | Button pin |
|-----|-----------|--------------|---------------|------------|
| 1 | A3 | 50 | 0 | 2 |
| 2 | A4 | 50 | 0 | 3 |
| 3 | A5 | 50 | 0 | 4 |
| 4 | A2 | 20 | 70 | 5 |
| 5 | A1 | 30 | 80 | 6 |
| 6 | A0 | 30 | 80 | 7 |

- **LED:** pin 8, through the 220 ohm resistor.
- **Buzzer:** pin 9.
- **Buttons:** connect each one between its pin and GND. The firmware uses the internal pull-ups.

The angles suit our prototype. If your pins sit too high or too low, change `HIGH_ANGLE` and `LOW_ANGLE` in the firmware.

> [!WARNING]
> Do not power six servos from the Arduino 5V pin. The current can reset the board. Use an external 5 V supply and connect its ground to the Arduino ground.

<p align="center"><img src="docs/images/servo-timing.png" width="100%" alt="Timing diagram of six servo channels as the cell changes from P to W. Dot 1 drops at 150 ms, dot 3 drops at 300 ms, dot 5 rises at 450 ms and dot 6 rises at 600 ms. Dots 2 and 4 stay up." /></p>

Commanded servo angles from P to W, computed from the firmware code. It moves one servo every 150 ms, in dot order, and skips dots already in place.

## Upload the firmware

1. Open `firmware/braille_tutor/braille_tutor.ino` in the Arduino IDE.
2. Select **Arduino Uno** and your port, then click **Upload**.
3. Open the Serial Monitor at **9600 baud** with line ending set to **Newline**.
4. Send `{"cmd":"ID"}`. You should see:

   ```json
   {"event":"READY","fw":"1.0.0","board":"uno","mode":"PRACTICE"}
   ```

5. Close the Serial Monitor. Only one program can use the port at a time.

## Using the app

1. Click anywhere once. Browsers block sound until you interact with the page.
2. Click **Connect** and choose the Arduino port.
3. Wait for the status to change from **Linking board...** to **Board ready**.
4. Choose a mode and a curriculum, then start pressing dots.

| | Practice | Test |
|---|----------|------|
| Pins | Raised | Lowered when the next symbol loads |
| On-screen pattern | Shown | Hidden |
| Buzzer on a correct dot | Click | Silent |
| Wrong dot | Low double tone and LED flash | Same |

In both modes the app also plays its own tones through the computer. After a solved pattern it moves on in two seconds.

<p align="center"><img src="docs/images/braille-alphabet.png" width="100%" alt="All 26 letters as six-dot Braille cells. A to J use the top four dots and share their cells with the digits 1 to 9 and 0. K to T add dot 3. U, V, X, Y and Z are A to E with dots 3 and 6. W is J with dot 6." /></p>

The Alphabet curriculum, drawn from `src/braille.ts`. The grey digits use the same cells in the Numbers curriculum.

### Controls

| Button | Key | Action |
|--------|-----|--------|
| On-screen dots | `1` to `6` | Press a dot |
| Practice / Test | `Space` | Switch mode |
| Alphabet | `A` | Switch to letters |
| Numbers | `N` | Switch to digits |
| Contractions | `C` | Switch to contractions |
| Hint | `H` | Speak the dots in the symbol |
| Repeat | `R` | Speak the dots again |
| Next | - | Load another symbol |
| Practice weak | - | Load one of the weakest symbols |
| Reset stats | - | Clear this session's progress |

The **Serial Monitor** panel shows messages to and from the board, and lets you send commands.

## Calibration

Use this if the wrong pin rises or a button registers as a different dot. Connect the board first, then click **Calibrate buttons & pins**.

1. **Buttons:** press physical buttons 1 to 6 in order.
2. **Servos:** the app raises one servo at a time. Click the dot that rose.
3. Click **Done**.

Both maps are saved in the browser's local storage, so you need to calibrate again on another browser or computer. Calibration changes the order of the dots, not the servo angles.

## Serial protocol

Messages are single-line JSON at 9600 baud, each ending in a newline. Keep commands under 160 characters.

### Commands (browser to board)

| Command | Example | Effect |
|---------|---------|--------|
| `ID` | `{"cmd":"ID"}` | Replies with `READY` |
| `SET_DOTS` | `{"cmd":"SET_DOTS","dots":[1,4,5],"label":"D","show":true}` | Sets a target, raised if `show` is true |
| `SET_TARGET` | `{"cmd":"SET_TARGET","char":"B","show":true}` | Sets a letter from A to Z |
| `SHOW_ANSWER` | `{"cmd":"SHOW_ANSWER"}` | Raises the current target |
| `CLEAR` | `{"cmd":"CLEAR"}` | Lowers all pins |
| `MODE` | `{"cmd":"MODE","mode":"TEST"}` | `PRACTICE` or `TEST` |
| `SIM_PRESS` | `{"cmd":"SIM_PRESS","dot":3}` | Simulates a button press |
| `TONE` | `{"cmd":"TONE","seq":[[1000,120],[1500,120]]}` | Plays up to six notes as `[Hz, ms]` |
| `LED` | `{"cmd":"LED","state":true,"ms":600}` | Controls the LED; without `ms` it stays on |
| `RESET` | `{"cmd":"RESET"}` | Restarts counters for the current target |

### Events (board to browser)

| Event | Fields |
|-------|--------|
| `READY` | `fw`, `board`, `mode` |
| `TARGET` | `char`, `mask`, `shown` |
| `BUTTON` | `dot`, `state` |
| `DOT_OK` | `dot`, `progress`, `total` |
| `RESULT` with outcome `CORRECT` | `char`, `attempts`, `misses`, `time_ms` |
| `RESULT` with outcome `WRONG_DOT` | `char`, `dot`, `attempts`, `misses` |
| `MODE` | `mode` |
| `RESET` | none |

In `mask`, the lowest bit is dot 1. For example, D (dots 1, 4 and 5) is `25`.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Arduino
    B->>A: ID
    A->>B: READY
    B->>A: MODE PRACTICE
    A->>B: MODE PRACTICE
    B->>A: SET_DOTS [1,2], label B
    A->>B: TARGET, mask 3
    Note over A: Learner presses 1, then 2
    A->>B: BUTTON 1, DOT_OK 1/2
    A->>B: BUTTON 2, DOT_OK 2/2
    A->>B: RESULT CORRECT
```

## Project structure

```
Braille/
|-- index.html                    Page markup
|-- src/
|   |-- index.ts                  App logic, serial link, calibration, audio
|   |-- braille.ts                Letter, digit and contraction patterns
|   |-- lottie.ts                 Animation
|   |-- style.css                 Styles
|-- public/
|   |-- audio-alphabet/           26 letter clips
|   |-- audio-numbers/            122 number clips
|   |-- audio-modes/              Mode and curriculum prompts
|   |-- images/                   Icons
|-- firmware/
|   |-- braille_tutor/            Main Arduino sketch
|   |-- glove_sensor/             Separate sensor test, not used by the tutor
|   |-- tests/                    Parser test
|-- tools/hwtest.sh               Hardware test for macOS
|-- vercel.json                   Deployment settings
```

`audio-alphabet/` and `audio-numbers/` at the root are copies of the folders in `public/`. The app uses the ones in `public/`.

## Testing

**Firmware parser**, on your computer with any C compiler:

```bash
cc firmware/tests/json_parser_test.c -o /tmp/json_parser_test && /tmp/json_parser_test
```

**Hardware**, on macOS with the board plugged in and the web app disconnected:

```bash
bash tools/hwtest.sh
```

The servos will move, and the script prints the board's replies. If it picks the wrong port, pass one: `bash tools/hwtest.sh /dev/cu.usbmodemXXXX`.

## Deployment

The live demo runs on Vercel, using the settings in `vercel.json`. To deploy by hand:

```bash
npx vercel --prod
```

GitHub Actions also builds every push and pull request to `main`. Its GitHub Pages deploy step only works if Pages is enabled in the repository settings.

## Troubleshooting

| Problem | Try this |
|---------|----------|
| **Connect** is disabled | Use desktop Chrome or Edge |
| Connection failed | Close the Arduino Serial Monitor and other tabs using the board |
| Port not listed | Use a USB data cable and plug in directly, not through a hub |
| Stuck on **Linking board...** | Upload the firmware again, then reconnect |
| `READY` keeps repeating, or pins drop | The board is resetting. Use an external 5 V supply with common ground |
| One servo does not move | Check its signal wire and power |
| Wrong pin rises | Run the calibration wizard |
| Pins stop too high or too low | Adjust the angles in the firmware |
| No sound | Click the page once and check the volume |

## Known limitations

- **Accuracy ignores wrong dots.** Misses are counted, but a symbol is only scored once it is solved, so its accuracy is always 100%. For now, selection mainly favours symbols not seen yet, and **Practice weak** uses the normal selection.
- **Progress is not saved.** Reloading the page clears it. Only calibration is kept.
- **Test mode does not reveal the answer on the pins.** The firmware supports `SHOW_ANSWER`, but the app does not send it yet.
- **Switching mode does not move the pins** until the next symbol loads.
- **The board does not know about calibration.** If the button and servo orders differ, its buzzer and LED may disagree with the app. The app is correct.
- **Digits have no number sign**, because it needs a second cell. They use the same patterns as A to J.
- **The `BLE` contraction needs review.** Its stored pattern (3-4-5) is the sign for "ar" in Unified English Braille.
- **Not yet tested with visually impaired learners.** This is a working prototype, not a finished teaching aid.

## Lessons learned

- **A parser bug froze the board.** `strtol()` does not move forward when there is no digit, so the code looped forever on `[`. It now skips such characters, and a test covers it.
- **Opening the port resets the Uno.** Commands sent during the restart were lost. The app now waits 1.2 seconds, sends `ID` and waits for `READY`.
- **Six servos moving together reset the board.** The firmware now moves one every 150 ms. An external supply is still needed.
- **The app depended on the board.** A brief USB drop made the page look dead, so the app now checks answers itself.
- **Blocking delays missed button presses.** The main loop now uses `millis()` for buttons, tones and servos.

## License and credits

Made by **Darsh Soni** | [darsh.codes@gmail.com](mailto:darsh.codes@gmail.com)

Licensed under the [Apache License 2.0](LICENSE).

Built with [Vite](https://vite.dev/), [lottie-web](https://github.com/airbnb/lottie-web) and [web-serial-polyfill](https://github.com/google/web-serial-polyfill). The serial connection follows the pattern in [GoogleChromeLabs/serial-terminal](https://github.com/GoogleChromeLabs/serial-terminal).
