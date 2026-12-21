# Active Protection System (APS)

{% hint style="info" %}
Introduced in **0.15**
{% endhint %}

The APS warns the crew about incoming threats and reacts to them automatically. It has two countermeasures: smoke (softkill) and interceptors (hardkill).

## Requirements

* A vehicle with the APS fitted. The T-90M has it.
* A crew member in the commander seat to switch the countermeasures on and off.
* Smoke rounds in the smoke launcher for softkill, and interceptors in the launchers for hardkill.

## How it works

When the vehicle spawns, hardkill is on and softkill is off. A sensor watches for threats up to 200 m away. Only the crew inside the vehicle hear the warnings.

| Threat | When it is raised |
| --- | --- |
| Laser detected | A laser briefly sweeps the vehicle. |
| Laser locking | A laser stays on the vehicle for 1.5 s or more. |
| IR detected | An IR seeker spots the vehicle. |
| IR locked | An IR seeker locks onto the vehicle. |
| Missile incoming | A guided missile is flying toward the vehicle. |

If several threats are active, the lowest row in the table wins.

```mermaid
flowchart TD
    A[Threat detected] --> B{Missile or rocket close?}
    B -- yes --> C{Hardkill on and a launcher faces it?}
    C -- yes --> D[Interceptor fires, 62-88% kill chance]
    C -- no --> E[Warning only]
    B -- no --> F{Softkill on and threat in front arc?}
    F -- yes --> G[Smoke burst]
    F -- no --> E
```

**Softkill** fires a burst of smoke rounds when the threat is inside the front 180° of the turret. Smoke only partly deflects laser-guided missiles, so it can fail.

**Hardkill** fires the launcher facing the missile when it comes within 45 m. See [Hardkill behaviour](#hardkill-behaviour).

**Sensor pods**: four pods (front, right, back, left) cover hardkill. If a pod is destroyed, hardkill stops working on that side and the crew hears a voice warning. Warnings and smoke keep working.

## Hardkill behaviour

Each launcher holds a limited number of interceptors and covers one sector around the turret. The kill chance is about 88% for a very close missile and falls to about 62% at the edge of the 45 m window.

1. The system picks a launcher in the sector the threat comes from.
2. If that sector has no launcher ready (empty or cooling down), it tries a **neighbouring** sector instead. The kill chance is then 15% lower, so 88% becomes about 75%.
3. If no neighbour is ready either, nothing fires and the crew hears a "tube failed to fire" voice line.

A launcher that fires successfully needs a short cooldown before it can fire again. Other launchers are not affected.

**Example:** you are hit from the front by two missiles in a row. The front launcher fires at the first one. For the second one, the front launcher is still cooling down, so the launcher on the front-left or front-right sector fires instead, with the lower chance. If the front launcher had been empty, the same fallback would apply.

## Usage

1. Sit in the commander seat.
2. Open the vehicle radial menu.
3. Select the entry you need.

| Keys | Action | Result |
| --- | --- | --- |
| Hold **`\`** | Open the radial menu | Shows the commander entries below. |
| Radial menu, **Hardkill: ON / OFF** | Hardkill | Enables or disables the interceptors. Shows **Need Reload** when empty. |
| Radial menu, **Softkill: ON / OFF** | Softkill | Enables or disables automatic smoke. |
| Radial menu, **Fire smoke** | Manual smoke | Fires one smoke burst by hand. |
| **`F`** at a launcher | Rearm | Rearms one launcher (see below). |
| **`F`** at a sensor pod | Repair | Repairs a destroyed sensor pod. |

### Gamepad

| Buttons | Action |
| --- | --- |
| Hold **`RB`**, or press **`View`** | Open the radial menu |

Use the radial menu entries as above.

All keys can be changed in **Settings > Keybinds** under the **RHS** category. **`F`** is the default interact key.

### Rearming

Each launcher is rearmed on its own.

1. Park near a fixed weapon supply station, such as an HQ or an ammunition truck.
2. Walk to the launcher on the turret.
3. Use the rearm action and wait for it to finish.

Rearming costs supplies for each interceptor loaded. A hand-held gadget is not enough.

### Repairing a sensor pod

Walk to the destroyed pod and use the repair action. No special role is needed.

## Known limitations

* Smoke does not fire if there is no gunner in the vehicle.
* Interceptors cannot stop shells.

## Planned features

* **Jamming (third countermeasure):** an electronic jammer alongside smoke and interceptors, modelled on systems like the Shtora-1. It confuses IR seekers without using smoke or limited rounds. The turret turns toward the threat so the jammer covers it, and it only works while the threat is inside the jammer cone.

## Related pages

* [Fire Control System](fire-control-system.md)
* [T-90M](../../redfor/vehicles/t-90m.md)
