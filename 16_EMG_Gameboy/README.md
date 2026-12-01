# EMG Gameboy

A 2-player game console you play with your muscles. Each player wears one EMG sensor on the forearm, and the games are shown on an 8x8 NeoPixel matrix. There are 4 games to choose from: **Pong**, **Tug of War**, **Quick Draw** and **Territory**.

## What You Need

- Arduino UNO R4 Minima
- Muscle BioAmp Shield and a BioAmp EXG Pill (one for each player)
- 2 BioAmp v3 cables
- 6 gel electrodes (3 for each player)
- 8x8 NeoPixel (WS2812) matrix
- 2 STEMMA cables (one for the EXG Pill, one for the matrix)
- Alcohol swabs or wet wipes
- A USB cable

## Setup

1. Stack the Muscle BioAmp Shield on the Arduino.
2. Connect the EXG Pill to `A2` and the NeoPixel matrix to pin `6` using the STEMMA cables. The shield's own channel is on `A0`.
3. Clean the skin with an alcohol swab. On each player's forearm, place the **positive** and **negative** electrodes on the muscle, and the **reference** on a bony spot like the elbow. See the [skin preparation guide](https://docs.upsidedownlabs.tech/guides/usage-guides/skin-preparation/index.html).
4. Install the **Adafruit NeoPixel** library from `Tools → Manage Libraries`.
5. Open `16_EMG_Gameboy.ino` in the Arduino IDE, select **Arduino UNO R4 Minima** and its port, and click **Upload**.

> **Tip:** Run it from a laptop on battery, or a power bank. Chargers add noise to the signal.

## Players

| Player   | Sensor              | Colour |
|----------|---------------------|--------|
| Player 1 | Shield (`A0`)       | Blue   |
| Player 2 | EXG Pill (`A2`)     | Orange |

## How to Play

1. When it turns on, the matrix shows a controller. Press the **button** on the shield to pick a game. Each press goes to the next game.
2. To start, both players relax, then **clench together**.
3. After the countdown (red, yellow, green), play.
4. The winner's colour flashes and a trophy is shown. Then the same game is ready again. Clench together to play again, or press the button to change the game.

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
| `BRIGHTNESS`                     | Matrix brightness (keep it low)                   |
| `SERPENTINE`, `FLIP_X`, `FLIP_Y` | Fix the picture if it looks scrambled or mirrored |
| `PONG_WIN_SCORE`, `QD_WIN_SCORE` | Points needed to win Pong and Quick Draw          |
| `TERR_TIME_MS`                   | Length of a Territory match                       |

**To set the threshold:** open the Serial Plotter at 115200 baud. `P1` and `P2` show each player's muscle signal, and `T1` and `T2` show the thresholds. Clench and relax, then set each threshold between the relaxed level and the clench level.

## Troubleshooting

| Problem                          | What to try |
|----------------------------------|-------------|
| Matrix stays dark                | Check the matrix is on pin `6` and the NeoPixel library is installed. |
| Picture looks scrambled or mirrored | Change `SERPENTINE`, `FLIP_X` or `FLIP_Y`. |
| Game does not start              | Both players must relax first, then clench together. Lower the thresholds if needed. |
| Moves happen without clenching   | Increase the threshold. Press the electrodes down firmly. |
| Noisy signal                     | Move away from chargers and AC appliances. See the [troubleshooting tips](https://docs.upsidedownlabs.tech/guides/troubleshoot/tips/index.html). |
