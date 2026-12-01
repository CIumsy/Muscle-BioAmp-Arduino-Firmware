# EMG Phone Control

Control your phone or tablet with your muscles. The Arduino reads muscle signals (EMG) from both forearms and works like a USB keyboard plugged into your device.

## What You Need

- Arduino UNO R4 Minima
- 2 EMG sensors (one for each arm), for example the Muscle BioAmp Shield and a BioAmp EXG Pill
- 2 BioAmp v3 cables
- 6 gel electrodes (3 for each arm)
- Alcohol swabs or wet wipes
- A phone or tablet that supports USB OTG, and a cable or adapter to connect the Arduino to it

## Setup

1. Connect the left forearm sensor to `A0` and the right forearm sensor to `A2`.
2. Clean the skin with an alcohol swab. On each arm, place the **positive** and **negative** electrodes on the forearm muscle, and the **reference** on a bony spot like the elbow. See the [skin preparation guide](https://docs.upsidedownlabs.tech/guides/usage-guides/skin-preparation/index.html).
3. Open `15_EMG_Phone_Control.ino` in the Arduino IDE, select **Arduino UNO R4 Minima** and its port, and click **Upload**.
4. Unplug the Arduino from your computer and connect it to your phone or tablet.
5. Open a notes app and do a quick clench with your left or right arm. The cursor should move. The LED on the Arduino blinks every time a key is sent.

> **Tip:** Keep the device off the charger while using it. Chargers add noise to the signal.

## Gestures

| Gesture                              | Key sent      |
|--------------------------------------|---------------|
| Quick clench, left arm               | `Left Arrow`  |
| Quick clench, right arm              | `Right Arrow` |
| Long clench (hold 0.5 s), left arm   | `Up Arrow`    |
| Long clench (hold 0.5 s), right arm  | `Down Arrow`  |
| Clench both arms together            | `Space`       |

## Controlling the Device

Your device has a built-in accessibility feature that lets each gesture do an action, like going Home or selecting an item.

- **iOS / iPadOS:** `Settings → Accessibility → Switch Control → Switches → Add New Switch → External`
- **Android:** `Settings → Accessibility → Switch Access → Settings → Assign switches`

Do a gesture, then choose its action. Repeat for each gesture. For example:

| Gesture                 | Action   |
|-------------------------|----------|
| Quick clench, left arm  | Previous |
| Quick clench, right arm | Next     |
| Long clench, left arm   | Scroll   |
| Long clench, right arm  | Home     |
| Clench both arms        | Select   |

Turn the feature on to start using it.

> **Tip:** Set up the accessibility shortcut first (`Settings → Accessibility → Accessibility Shortcut`). Then you can turn the feature off quickly if you get stuck: triple-click the side button on iOS / iPadOS, or hold both volume keys on Android.

## Playing Games

**iOS / iPadOS:** Go to `Settings → Accessibility → Switch Control → Recipes → Create New Recipe`. Assign each switch to a game controller button, then select the recipe in **Launch Recipe**. Open a game that supports controllers and turn Switch Control on.

**Android:** Not tested yet. You can try apps that turn key presses into taps and swipes.

Feel free to explore other actions and recipes to find what works best for you.

## Settings

You can change these at the top of the sketch:

| Setting                    | What it does                                    |
|----------------------------|-------------------------------------------------|
| `THRESHOLD1`, `THRESHOLD2` | How strong a clench must be (left, right)       |
| `LONG_MS`                  | How long to hold for a long clench              |
| `CH1_SHORT_KEY` ... `BOTH_KEY` | Which key each gesture sends                |

**To set the threshold:** uncomment `#define DEBUG`, upload, and open the Serial Plotter at 115200 baud. Clench each arm and set the threshold between the relaxed level and the clench level. Comment `#define DEBUG` again when done.

## Troubleshooting

| Problem                          | What to try |
|----------------------------------|-------------|
| Device does not react            | Check that it supports USB OTG. Try another cable or adapter. |
| Keys are sent without clenching  | Increase the threshold. Press the electrodes down firmly. |
| Clenches are missed              | Decrease the threshold. Check the electrodes are on the muscle. |
| Noisy signal                     | Move away from chargers and AC appliances. See the [troubleshooting tips](https://docs.upsidedownlabs.tech/guides/troubleshoot/tips/index.html). |
