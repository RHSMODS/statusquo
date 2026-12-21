# Fire Control System (FCS)

{% hint style="info" %}
Introduced in **0.17**
{% endhint %}

The Fire Control System measures the range to your target and lays the gun on the right elevation for the ammunition you have loaded. The reticle stays in the centre of the sight, you keep it on the target and fire.

## Requirements

* A vehicle with the FCS fitted: T-90M (gunner and commander cupola) or Kurganets-25.
* You must be in the gunner seat, or in the commander cupola with its own sight.
* The FCS must be on. It is on when the vehicle spawns.

## How it works

1. You keep the reticle on the target and press **`C`** (gamepad: **`X`**).
2. After a short delay (1 s by default, shown as a progress bar on the HUD) the FCS reads the range, up to 5000 m.
3. It computes the **superelevation** for the selected weapon and ammunition, and the **parallax** between the sight and the gun.
4. The **gun** moves to the solution. The sight and the reticle do not move, so the shell lands where the reticle points.

You will see the barrel rise a little after the measurement. This is intended.

The FCS also leads moving targets. While you keep tracking the target during the measurement, it uses the speed of your tracking and the flight time of the shell to add lead.

```mermaid
flowchart LR
    A[Reticle on target] --> B[Press rangefinder key]
    B --> C[Measuring: progress bar]
    C --> D[Range, ballistics, parallax and lead]
    D --> E[Gun slews to the solution]
    E --> F[Fire]
```

The solution is computed for the weapon and ammunition **selected at the time of the measurement**. The coaxial gun works the same way. If you change weapon or ammunition the solution resets within about 1 s and you need to measure again.

Parallax is not applied below 100 m.

## Usage

| Keys | Action | Result |
| --- | --- | --- |
| **`C`** | Measure range | Starts the measurement and applies the solution. Works only in the sight. |
| Hold **`C`** (0.6 s) | Reset range | Clears the solution and returns the gun to its normal position. |
| Hold **`\`**, then **FCS [ON]** / **FCS [OFF]** | Switch the FCS | Only on vehicles that have this entry. The T-90M does not, so its FCS is always on. Off gives the old behaviour. |
| **`Space`** | Toggle turret stabilization | Turns the gun stabilizer on or off. |

### Gamepad

| Buttons | Action |
| --- | --- |
| **`X`** | Measure range |
| Hold **`RB`**, or press **`View`** | Open the radial menu |
| Hold **`RB`** + **`A`** | Toggle turret stabilization |

The reset range action has no gamepad binding.

All keys can be changed in **Settings > Keybinds** under the **RHS** category. **`F`** is the default interact key.

## Known limitations

* The gun cannot be moved more than 10° from the sight line by the FCS.
* The elevation limits of the vehicle still apply. A solution outside the gun limits is clamped.
* After a weapon or ammunition change you must measure again.
* The Kurganets-25 FCS is still being tested.

## Related pages

* [Autoloader](autoloader.md)
* [T-90M](../../redfor/vehicles/t-90m.md)
