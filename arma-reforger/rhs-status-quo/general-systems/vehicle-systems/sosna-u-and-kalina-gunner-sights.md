# Sosna-U and Kalina (Gunner Sights)

{% hint style="info" %}
Introduced in **0.17**
{% endhint %}

The T-90M gunner looks through one sight with two channels: **Sosna-U** for day and night vision, and **Kalina** for thermal vision. This page explains what you see in each channel and how to use it.

## Requirements

* A T-90M, in the gunner seat.
* You must be looking through the sight (ADS).

## How it works

### Channels

| Channel | Vision | Zoom |
| --- | --- | --- |
| **Sosna-U** | Normal, or Night | Two levels: 4x and 12x. |
| **Kalina** | Thermal | Three levels: **ШПЗ** (wide, 9°), **УПЗ** (narrow, 3°) and **УПЗ*2** (narrow, digital, 1.5°). |

You change channel with **`N`**. The screen goes black for about a second during the change. See [Vehicle Sights and Thermal Vision](vehicle-sights-and-thermal-vision.md) for the controls shared by all sights.

### Sosna-U display

Sosna-U has a small LED matrix at the bottom of the sight. It spells the state of the fire control system in Russian:

| Text | Meaning |
| --- | --- |
| **ОСН** | Main mode. Normal operation. |
| **ССУ** | Stabilizer fault. Shown solid when the turret stabilizer is off. |
| **ЦУ** | Target designation. Blinks while a Hunter-Killer mark is active and your sight is not yet aligned with it. It stops when you aim within 3° of the mark. |

The matrix also shows the rangefinder reading and the loaded ammunition, and a **ГОТ** light ("ready") that goes dark while the rangefinder is measuring or the autoloader is cycling. At the start, the display runs a short boot sequence.

The reticle has an illumination glow for low light. A light parallax kick moves the background a little when you move the aim, so the view feels like a real sight.

### Kalina display

Kalina is a digital screen. A footer bar shows four fields: ready, ammunition, range and mode. Before the first range reading the range shows dashes.

Messages you can see:

| Message | When |
| --- | --- |
| **ПОЛЕ ЗРЕНИЯ: ...** | A short notice (2 s) with the new field of view after a zoom change. |
| **ИНИЦИАЛИЗАЦИЯ ОХЛАЖДЕНИЯ** | Blinks while the thermal sensor cools down after its first use. The cooldown is 10 seconds, and the crew hears a voice line when the sensor is ready. |

On УПЗ*2 the image is blocky on purpose. The real digital zoom enlarges the narrow image and loses resolution.

The thermal image has four **gain** steps with a needle indicator. Use gain to bring out targets in cold or hot conditions.

### Automatic target tracking (ASC)

At **УПЗ** or **УПЗ*2** the sight can draw a box around targets. The box covers the whole target including the turret, has a minimum size on screen and a black outline. At **ШПЗ** the boxes are not shown.

Hold **`Space`** to capture the target in the box, and the stabilizer keeps your aim on it.

### Hunter-Killer marks

When the commander marks a target for you (see [PKPAN Sight](pkpan-commander-sight.md)), the sight shows a box on it, not a dot, and **ЦУ** blinks until you aim at it. You can also move the turret onto the active mark from the radial menu.

## Usage

| Keys | Action | Result |
| --- | --- | --- |
| **`N`** | Next channel | Sosna-U day, Sosna-U night, Kalina thermal. |
| **`Alt`** + wheel | Zoom | Moves to the next zoom level of the channel. |
| **`Shift`** + wheel up / down | Gain | One step more or less gain, in thermal. |
| **`C`** | Measure range | Measures the range and applies the fire solution. See [Fire Control System](fire-control-system.md). |
| **`Space`** | Toggle stabilizer | Turns the turret stabilizer on or off. |
| Hold **`Space`** | Capture target | Locks the aim on the tracked target. |
| Hold **`\`**, then **Thermal Filter** | Change filter | WHT (white-hot) or BHT (black-hot). |
| Hold **`\`**, then **HK: Aim Turret** | Aim at the mark | Turns the turret to the active Hunter-Killer mark. |

### Gamepad

| Buttons | Action |
| --- | --- |
| **D-pad up** | Next channel |
| **`X`** | Measure range |
| Hold **`RB`** + **D-pad up** / **down** | Gain up / down |
| Hold **`RB`** + **`A`** | Toggle stabilizer |
| Hold **`RB`**, or press **`View`** | Open the radial menu |

All keys can be changed in **Settings > Keybinds** under the **RHS** category.

## Known limitations

* The channel change always has a short black screen.
* The target boxes only work at **УПЗ** and **УПЗ*2**.
* A small residual lag in the sight after firing can appear for a gunner on a client when the server runs at a low frame rate.

## Related pages

* [Vehicle Sights and Thermal Vision](vehicle-sights-and-thermal-vision.md)
* [Fire Control System](fire-control-system.md)
* [PKPAN Sight (commander)](pkpan-commander-sight.md)
* [Vehicle Radial Menu](vehicle-radial-menu.md)
* [T-90M](../../redfor/vehicles/t-90m.md)
