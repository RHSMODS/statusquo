# Fire Suppression

{% hint style="info" %}
Introduced in **0.15**
{% endhint %}

Fire Suppression puts out a fire in the vehicle, either on its own or on command, and protects the crew while it works.

## Requirements

* A vehicle with the system fitted. The T-90M, T-14, K-17 and K-4386 have it.
* For manual use: any crew member, or anyone at the extinguisher point on the hull.

## How it works

When a fire starts in the vehicle:

1. The fire stays visible for about 3 seconds.
2. The system puts it out on its own and releases extinguishing agent from several points on the vehicle, with a sound.
3. The crew is protected while it works: the fire cannot set off secondary explosions.

You can also trigger it by hand to put out the fire at once. After it fires, the system needs **60 seconds** to be ready again. The menu entry counts the time down.

```mermaid
flowchart TD
    A[Fire starts] --> B{System ready?}
    B -- no --> C[Fire keeps burning]
    B -- yes --> D[Fire visible for 3 s]
    D --> E[Auto extinguish]
    A --> F[Manual trigger]
    F --> E
    E --> G[Cooldown 60 s]
```

## Usage

| Keys | Action | Result |
| --- | --- | --- |
| Hold **`\`** | Open the radial menu | Shows the entries for your seat. |
| Radial menu (any seat), **Fire Suppression** | Put out the fire | Puts out the fire at once. The entry shows **Fire Suppression: Cooldown** and then the seconds left. |
| **`F`** at the extinguisher point | Put out the fire | Same as the radial menu, from outside the vehicle. |

### Gamepad

| Buttons | Action |
| --- | --- |
| Hold **`RB`**, or press **`View`** | Open the radial menu |

Use the radial menu entry as above.

All keys can be changed in **Settings > Keybinds** under the **RHS** category. **`F`** is the default interact key.

## Known limitations

* The system puts out the fire only once per cooldown. A second fire within 60 s keeps burning.
* The extinguishing agent does not repair damage. It only stops the fire.

## Related pages

* [Engine Smoke System](engine-smoke-system.md)
* [T-90M](../../redfor/vehicles/t-90m.md)
