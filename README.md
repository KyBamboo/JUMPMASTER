# JUMPMASTER

A behind-the-lines airborne commando game. Jump from a transport, steer your canopy into enemy country, hit the objective, and make the helicopter at the LZ before the exfil window closes.

![JUMPMASTER — standing in the door over Operation Timberwolf](screenshots/hero.png)

**[▶ Play in your browser](https://kybamboo.github.io/JUMPMASTER/jumpmaster.html)** — or download [`jumpmaster.html`](jumpmaster.html) and open it. No install, no server, runs offline.

## How to play

1. **Brief.** Pick an operation, pick which of your four rangers goes in, and pack the loadout. Everything has weight; you can carry 32 lb.
2. **Drop.** You start in the door of the transport. Drop up to three supply pods along the flight path (**E** or click), then **SPACE** to jump.
3. **Canopy.** Steer with **WASD** to a quiet landing. Guards may notice a parachute and come looking, but nobody opens fire until your boots are on the ground.
4. **Infiltrate.** Standing, you're spotted at about 34 m. Crawling (**C**) cuts that to about 10 m; crawling into brush or under trees hides you almost completely. Crawling also reveals buried mines nearby. Gunfire and explosions bring everyone running.
5. **Objective.** Destroy targets with grenades, LAW rockets, or demolition charges (bridge piers need a charge). Free POWs with **E** and they follow you. Pick up intel with **E**.
6. **Exfil.** Get to the helicopter at the LZ — with the POWs you freed — before the clock runs out.

**Fair sight:** an enemy who isn't on your screen can't spot you or shoot at you. If you can't see him, he can't see you.

## The roster

You command four elite rangers, each with a name, rank, and service record (names are editable on the Roster screen). A ranger who is killed, or left behind when the exfil window closes, is gone for good. Quitting once he's on the ground counts as leaving him behind. Lose all four and the campaign starts over from the beginning. Finish all twelve operations to complete the campaign.

## Night operations

![Night vision — a searchlight catches the ranger at the compound wire](screenshots/night.png)

Three operations are flown at night. In the dark the enemy sees only half as far — unless you step into a floodlight or a tower's searchlight beam.

- **Night vision (N)** lets you see in the dark.
- **Flares (T)** light a 26 m circle for about 25 seconds. You can see everything under them, and so can the enemy; troops nearby come to look.
- Raise the alarm at night and the enemy puts up flares over you.

## Controls

| Key | Action |
|---|---|
| **W A S D** | Move · steer the parachute |
| **Mouse** | Aim · left click uses the selected weapon |
| **Right click / G** | Throw a grenade at the cursor |
| **1 2 3 4 · Q** | Carbine · Grenade · LAW · Charge · last weapon |
| **R** | Reload |
| **C** | Crawl / stand |
| **Shift** | Sprint |
| **E** | Free prisoner · take intel · set charge · drop pod from the aircraft |
| **F** | Knife — silent takedown |
| **H** | Field dressing (+45 HP) |
| **Space** | Jump from the aircraft |
| **M / Tab** | Map — the game pauses while it's open |
| **T** | Illumination flare at the cursor (night) |
| **N** | Night vision on / off (night) |
| **Wheel** | Camera zoom |
| **Esc / P** | Pause |

## Operations

| # | Operation | Theater | Objective |
|---|---|---|---|
| 1 | TIMBERWOLF | Forest | Destroy 2 ammo stockpiles |
| 2 | LANTERN | Forest | Free POWs — 3 held, bring out at least 2 |
| 3 | GRAY HERON | Forest | Drop the bridge (2 piers) |
| 4 | DUST DEVIL | Desert | Destroy 3 SAM launchers |
| 5 | MIRAGE | Desert | Recover the minefield charts |
| 6 | SCORPION | Desert | Destroy 4 fuel tanks |
| 7 | WHITEOUT | Arctic | Destroy the radar dish and its generator |
| 8 | ICEBREAKER | Arctic | Free POWs — 4 held, bring out at least 2 |
| 9 | NORTHERN LIGHTS | Arctic · dusk | Destroy the comms mast, recover intel |
| 10 | NIGHTJAR | Forest · night | Free POWs — 3 held, bring out at least 2 |
| 11 | BLACK SAND | Desert · night | Destroy 2 ammo stockpiles, recover intel |
| 12 | POLAR NIGHT | Arctic · night | Destroy the comms mast and 2 fuel tanks |

Operations can be flown in any order. Difficulty (Recruit / Ranger / Veteran) and graphics quality are in Settings. Progress is saved in your browser.

## License

[MIT](LICENSE) © 2026 Kyle Timothy Tucker. Inspired by MicroProse's *Airborne Ranger* (1987); not affiliated with its rights holders. All art, sound, names, and missions are generated in code. Bundles [three.js](https://threejs.org) r159 (MIT).
