# EMG Gameboy

A 2-player game console you play with your muscles. Each player wears one EMG sensor on the forearm, and the games are shown on an 8x8 NeoPixel matrix. There are 4 games to choose from: **Pong**, **Tug of War**, **Quick Draw** and **Territory**.

## What You Need

These come with the [DIY Neuroscience Kit Pro](https://store.upsidedownlabs.tech/product/diy-neuroscience-kit-pro/):

- Arduino UNO R4 Minima
- Muscle BioAmp Shield and a BioAmp EXG Pill (one for each player)
- 2 BioAmp v3 cables
- 6 gel electrodes (3 for each player)
- 2 STEMMA cables (3-pin): one with female ends for the EXG Pill, and one with male ends for the matrix
- 2 sets of 3 jumper wires (female to male): one is spare, and is used for the matrix
- Alcohol swabs or wet wipes
- A USB cable

You also need:

- 8x8 WS2812B matrix (tested with a WS2812B-64 board)
- A soldering iron
- A USB-C power bank, or a laptop running on battery

> **Important:** Whenever the electrodes are on, power the setup only from a USB-C power bank or a laptop running on battery. Never use a wall charger. Chargers also add noise to the signal.

## Setup

### Step 1: Prepare the LED matrix

Take the spare set of 3 jumper wires and cut off the **male** ends. Strip the cut ends and solder one wire to each of these 3 pads on the **input side** of the matrix. The **female** ends stay free, for connecting to the STEMMA cable later.

- `V+` (may be labelled `Vin` or `5V`)
- `V-` (may be labelled `GND`)
- `IN` (may be labelled `Din`)

> Use `IN`, not `OUT`. `OUT` is on the other side, for chaining more matrices.

### Step 2: Connect everything

1. Stack the Muscle BioAmp Shield on the Arduino.
2. Connect the EXG Pill to the shield's `A2` port with a STEMMA cable. The shield's own channel is on `A0`.

| STEMMA cable wire    | EXG Pill pin |
|----------------------|--------------|
| Red (VCC)            | `VCC`        |
| Black (GND)          | `GND`        |
| Yellow (Signal, A2)  | `OUT`        |

3. Plug the other STEMMA cable into the shield's `D6` port. Connect its male ends to the matrix wires:

| STEMMA cable wire    | LED matrix wire |
|----------------------|-----------------|
| Red (VCC)            | `V+`            |
| Black (GND)          | `V-`            |
| Yellow (Signal, D6)  | `IN`            |

> **Note:** Double-check red and black before powering on. Connecting them the wrong way round can damage the matrix.

The matrix takes its power from the shield's `D6` port, which gets 5V from the Arduino's USB-C port. This was tested with a WS2812B-64 matrix at the default `BRIGHTNESS` of 20, powered from a laptop USB port and from a USB-C power bank.

### Step 3: Upload the code

1. Install the **Adafruit NeoPixel** library from `Tools → Manage Libraries`.
2. Open `16_EMG_Gameboy.ino` in the Arduino IDE, select **Arduino UNO R4 Minima** and its port, and click **Upload**.

### Step 4: Place the electrodes

Plug one BioAmp cable into the Muscle BioAmp Shield (Player 1) and the other into the EXG Pill (Player 2). Snap the electrodes onto the cable ends.

Clean the skin with an alcohol swab. On each player's forearm, place the **positive** and **negative** electrodes on the muscle, and the **reference** on a bony spot like the elbow. See the [skin preparation guide](https://docs.upsidedownlabs.tech/guides/usage-guides/skin-preparation/index.html).

## Players

| Player   | Sensor              | Colour |
|----------|---------------------|--------|
| Player 1 | Shield (`A0`)       | Blue   |
| Player 2 | EXG Pill (`A2`)     | Orange |

## How to Play

1. When it turns on, the matrix shows a controller. Press the **SW1** button on the shield to pick a game. Each press goes to the next game.
2. To start, both players relax, then **clench together**.
3. After the countdown (red, yellow, green), play.
4. The winner's colour flashes and a trophy is shown. Then the same game is ready again. Clench together to play again, or press **SW1** to change the game.

## Games

**1. Pong**
Your paddle moves right while you clench and left when you relax. Hit the ball back. The ball gets faster over time. First to 5 points wins.

**2. Tug of War**
Clench and relax quickly to pull the white marker towards your side. The first to pull it all the way wins.

**3. Quick Draw**
Wait while the square is red. When the screen turns green, clench as fast as you can. Clench too early and the other player gets the point. First to 3 points wins.

**4. Territory**
Your dot moves by itself. Clench to turn left. Leave your land to draw a line, then come back to capture the area inside. If you hit your own line, or the other player hits your line, you lose your land. The first to own 40 squares, or whoever owns more after 60 seconds, wins.

## Settings

You can change these at the top of the sketch:

| Setting                          | What it does                                      |
|----------------------------------|---------------------------------------------------|
| `P1_THRESHOLD`, `P2_THRESHOLD`   | How strong a clench must be for each player       |
| `BRIGHTNESS`                     | Matrix brightness (tested at 20)                  |
| `SERPENTINE`, `FLIP_X`, `FLIP_Y` | Fix the picture if it looks scrambled or mirrored |
| `PONG_WIN_SCORE`, `QD_WIN_SCORE` | Points needed to win Pong and Quick Draw          |
| `TERR_TIME_MS`                   | Length of a Territory match                       |

**To set the threshold:** open the Serial Plotter at 115200 baud. `P1` and `P2` show each player's muscle signal, and `T1` and `T2` show the thresholds. Clench and relax, then set each threshold between the relaxed level and the clench level, and upload the sketch again.

## Troubleshooting

| Problem                          | What to try |
|----------------------------------|-------------|
| Matrix stays dark                | Check the cable is in the `D6` port and the signal wire goes to `IN` (not `OUT`). Check the NeoPixel library is installed. |
| Picture looks scrambled or mirrored | Change `SERPENTINE`, `FLIP_X` or `FLIP_Y`. |
| Game does not start              | Both players must relax first, then clench together. Lower the thresholds if needed. |
| Moves happen without clenching   | Increase the threshold. Press the electrodes down firmly. |
| Noisy signal                     | Move away from chargers and AC appliances. See the [troubleshooting tips](https://docs.upsidedownlabs.tech/guides/troubleshoot/tips/index.html). |
