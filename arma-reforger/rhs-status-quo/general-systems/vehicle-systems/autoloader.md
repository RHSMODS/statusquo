# Autoloader

{% hint style="info" %}
Introduced in **0.17**
{% endhint %}

The T-90M has a carousel autoloader for the 2A46M-5 125 mm gun. The carousel holds 22 rounds of four ammunition types. You choose the type, and the autoloader brings that round to the breech after every shot.

## Requirements

* A T-90M.
* A gunner to select the ammunition type.
* A fixed weapon supply station nearby to refill the carousel.

## How it works

The carousel starts with 7 APFSDS, 7 HEAT, 6 HE-Frag and 2 ATGM rounds. Each cell holds one real round, so the counts go down as you fire.

After a shot the cycle runs in this order:

1. The breech recoils and the spent propellant case appears in the holster.
2. The arm lifts the case and throws it out through the extraction window.
3. The carousel turns to the nearest cell with the selected ammunition.
4. The elevator lifts the round and the pusher seats it, with its propellant charge, in the breech.

```mermaid
flowchart LR
    A[Shot] --> B[Spent case ejected]
    B --> C[Carousel turns to next cell]
    C --> D[Elevator and pusher load the round]
    D --> E[Ready to fire]
```

The reload time is a base time for the ammunition type plus the time the carousel takes to turn. The base time is 5.5 s for APFSDS, HEAT and HE-Frag, and 7 s for the ATGM. A cell farther away makes the cycle longer.

While the cycle runs:

* The gun is held at a fixed loading elevation.
* The [Fire Control System](fire-control-system.md) is suspended.
* You cannot fire. The same applies while the ammunition type is being changed.

Everyone nearby sees the whole cycle, including players who join later.

## Usage

| Keys | Action | Result |
| --- | --- | --- |
| Hold **`\`** | Open the radial menu | The gunner sees the ammunition entries. |
| Radial menu, **APFSDS**, **HEAT**, **HE-Frag**, **ATGM** | Select ammunition | Selects the next round. Each entry shows the rounds left and **[SELECTED]** or **[LOADED]**. |
| **`F`** in the turret | Select ammunition | Same as the radial menu, from the turret seat. |
| **`F`** at the reload point outside | Load round | Puts one round of that type in the next empty cell. |

### Gamepad

| Buttons | Action |
| --- | --- |
| Hold **`RB`**, or press **`View`** | Open the radial menu |

Use the radial menu entries as above.

All keys can be changed in **Settings > Keybinds** under the **RHS** category. **`F`** is the default interact key.

A type with no rounds left is hidden from the radial menu. When the selected type runs out, the autoloader switches to the nearest round of another type.

### Refilling the carousel

1. Park near a fixed weapon supply station, such as an HQ or an ammunition truck.
2. Walk to the turret reload point.
3. Use the action for the ammunition type you want.

Each use loads **one round** into the next empty cell and costs supplies.

## Known limitations

* You must stay near the supply station for the whole refill.
* The autoloader is only fitted to the T-90M.

## Related pages

* [Fire Control System](fire-control-system.md)
* [T-90M](../../redfor/vehicles/t-90m.md)
