# PKPAN Sight (Commander Panoramic Sight)

{% hint style="info" %}
Introduced in **0.17**
{% endhint %}

The PKPAN sight is the commander's panoramic sight on the T-90M. It is a 2D sight like the gunner's one, with its own display and controls.

{% hint style="warning" %}
The PKPAN sight is **not** the PKPAN PMF. The PMF is the touchscreen next to the commander, with a map and a status window. See [PKPAN PMF](pkpan-pmf.md).
{% endhint %}

## Requirements

* A T-90M, in the commander seat.
* You must be looking through the sight (ADS).

## How it works

The PKPAN has day and thermal channels, a gain control and the same fire control as the gunner. The commander can also use the sight to **mark targets** for the gunner.

### Display

The top bar shows the state of the systems and the target:

| Field | Meaning |
| --- | --- |
| **FC** | Fire control. Reads **FC000** when working and **FC404** when the turret drives are destroyed. |
| **McOK** | Status field. Fixed text. |
| **TV / TP** | Active channel: television (day) or thermal. |
| Target ID | Identifier of the tracked target. |
| **V0** | Speed of the tracked target. |
| **BC** | Ballistic computer. Reads **BC000** when working and **BCERR** when it is destroyed. |
| **BK** | Ammunition and ready state. |

The bottom bar shows the ready state, the range, the sensor word and the azimuth. The top right shows a compass with the azimuth in **mils**. A short message appears for a moment when you change the gain, focus or field of view.

The reticle is a simple cross. Corner brackets mark the target the sight is tracking.

### Fire control

The commander has the same rangefinder and fire solution as the gunner. See [Fire Control System](fire-control-system.md).

### Marking targets for the gunner (Hunter-Killer)

The commander can mark up to three targets. The gunner then sees them in the sight and can turn the turret to them.

1. Look at the target through the sight.
2. Hold **`\`**, then choose **HK: Add Target**. The point under the crosshair is marked.
3. Choose **HK: Set Priority** to make a mark the first target.
4. Choose **HK: Delete Target** while aiming at a mark to remove it.

The commander entries only appear while the gunner has the Hunter-Killer switched on.

## Usage

| Keys | Action | Result |
| --- | --- | --- |
| **`N`** | Next channel | Cycles the day and thermal channels. |
| **`Alt`** + wheel | Zoom | Next fixed zoom level. |
| **`Shift`** + wheel up / down | Gain | One step more or less gain, in thermal. |
| **`C`** | Measure range | Measures the range. |
| Hold **`\`**, then **HK: Add Target** | Mark a target | Marks the crosshair point for the gunner. |
| Hold **`\`**, then **HK: Set Priority** | Prioritize | Makes the mark under the crosshair the first target. |
| Hold **`\`**, then **HK: Delete Target** | Delete a mark | Removes the mark under the crosshair. |

### Gamepad

| Buttons | Action |
| --- | --- |
| **D-pad up** | Next channel |
| **`X`** | Measure range |
| Hold **`RB`** + **D-pad up** / **down** | Gain up / down |
| Hold **`RB`**, or press **`View`** | Open the radial menu |

All keys can be changed in **Settings > Keybinds** under the **RHS** category.

## Known limitations

* The PKPAN display is still being finished. Some fields are fixed text for now.
* The gain of the commander sight does not affect the gunner sight, and the other way around.

## Related pages

* [Sosna-U and Kalina (gunner sights)](sosna-u-and-kalina-gunner-sights.md)
* [Vehicle Sights and Thermal Vision](vehicle-sights-and-thermal-vision.md)
* [PKPAN PMF (commander screen)](pkpan-pmf.md)
* [Vehicle Radial Menu](vehicle-radial-menu.md)
* [T-90M](../../redfor/vehicles/t-90m.md)
