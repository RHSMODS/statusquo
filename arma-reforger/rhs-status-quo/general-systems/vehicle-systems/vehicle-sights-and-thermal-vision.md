# Vehicle Sights and Thermal Vision

{% hint style="info" %}
Introduced in **0.15**
{% endhint %}

RHS vehicle sights can switch between normal, night and thermal vision, zoom between fixed levels, and tune the thermal image. This page covers the controls shared by every vehicle sight that uses the RHS sight system. For the T-90M sights themselves see [Sosna-U and Kalina](sosna-u-and-kalina-gunner-sights.md) and [PKPAN Sight](pkpan-commander-sight.md).

## Requirements

* A vehicle with an RHS sight (T-90M, T-14, Kurganets-25, K-17, K-4386).
* You must be looking through the sight (ADS). Vision modes and thermal controls only work in the sight.
* Night vision and thermal only exist on sights that are fitted with them.

## How it works

### Vision modes

A sight has up to three vision modes: **Normal**, **Night** (NVG) and **Thermal**. The **N** key moves to the next one that the sight has.

| Sight has | Cycle with **`N`** |
| --- | --- |
| Night and thermal | Normal, Night, Thermal, Normal |
| Thermal only | Normal, Thermal, Normal |
| Night only | Night on and off |

The radial menu can also pick a mode directly (see below). Your mode is kept when you change zoom.

On the T-90M the screen goes **solid black for 1 s** during every change, like the real sight switching channels. Pressing **`N`** again during the blink does nothing.

### Zoom

Zoom steps are fixed levels. Each sight has its own set of levels, for example 4x and 12x on Sosna-U. After a zoom change the sight blocks another change for a short time (1 s on the T-90M).

### Thermal image

The thermal image has two filters:

| Filter | Name | Look |
| --- | --- | --- |
| 1 | **WHT** | White-hot: warm objects are bright. |
| 2 | **BHT** | Black-hot: warm objects are dark. |

You switch filter from the radial menu. **`N`** always enters thermal with filter 1 first.

**Gain** changes how much of the temperature range the image shows. A low gain gives a calm, wide image. A high gain narrows the range and makes small temperature differences stand out. The T-90M has **four** gain steps.

The sight can also use **digital zoom**: on a sight that has it, the highest level enlarges the already narrow thermal image and makes it blocky, like the real digital zoom.

{% hint style="info" %}
The T-90M Kalina thermal sight needs **10 seconds** to cool down the first time you switch it on. A warning shows while it runs, and the crew hears a voice line when it is ready. The count pauses while you are out of the sight.
{% endhint %}

Thermal switches itself off when you leave the sight or switch to third person.

## Usage

| Keys | Action | Result |
| --- | --- | --- |
| **`N`** | Next vision mode | Cycles Normal, Night, Thermal. |
| **`Alt`** + mouse wheel | Zoom in or out | Moves to the next fixed zoom level. |
| **`Shift`** + wheel up | Gain up | One step more gain, in thermal. |
| **`Shift`** + wheel down | Gain down | One step less gain, in thermal. |
| Hold **`\`**, then **Vision: Normal**, **Night** or **Thermal** | Pick a mode | Jumps straight to that mode. |
| Hold **`\`**, then **Thermal Filter** | Change filter | Switches between WHT and BHT. |

### Gamepad

| Buttons | Action |
| --- | --- |
| **D-pad up** | Next vision mode |
| Hold **`RB`** + **D-pad up** | Gain up |
| Hold **`RB`** + **D-pad down** | Gain down |
| Hold **`RB`**, or press **`View`** | Open the radial menu |

All keys can be changed in **Settings > Keybinds** under the **RHS** category.

## Known limitations

* The mode and thermal entries in the radial menu only appear for sights that have those modes.
* A very short press of **`Alt`** can flicker the sight for a moment. The sight ignores it, so it does not lose your mode.
* Gain works only on thermal sights that have gain steps configured.

## Related pages

* [Sosna-U and Kalina (gunner sights)](sosna-u-and-kalina-gunner-sights.md)
* [PKPAN Sight (commander)](pkpan-commander-sight.md)
* [Vehicle Radial Menu](vehicle-radial-menu.md)
* [Default Key Bindings](../default-key-binds.md)
