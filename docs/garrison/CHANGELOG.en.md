# WarTech Reforged 2.1.0 — changelog

Experimental build **2.1.0-garrison-dev157** for Minecraft 1.12.2 and HBM NTM Community Edition 2.6.1.0.

# New in dev157

- **Fixed: left-clicking in a vehicle disconnected you from the world.** The vehicle camera could aim at your own character, so the click counted as an attack on yourself and the server closed the connection. It affected drivers and passengers in singleplayer and multiplayer.
- The same protection covers the attack action bound to a keyboard key and the drone camera.
- Gunner fire, item use and attacks on foot work as before.

Update the JAR on the server and on every client. A dev156 client cannot join a dev157 server.

# New in dev156 since dev148

## New vehicles

- **8×8 Armoured Carrier.** Driver, gunner and six soldiers. A turret firing 7.62 rounds and a working rear ramp.
- **Tracked IFV.** Driver, gunner and six soldiers. A 30 mm gun with moving tracks, turret and ramp.
- **Bastion heavy tank.** Driver and gunner seats, tank shells, and a sight with a reload bar. Each track has its own condition. A broken track stops the tank, while the turret keeps working as long as it has power.
- **6×6 Supply Truck.** Nine cargo slots, with panel buttons to exchange items with a linked stockpile.
- **6×6 Recovery Truck.** Tows empty allied vehicles by cable and repairs them with kits.
- Kits for all five vehicles, and the tank shells, are made on a regular crafting table.

## Work for NPCs

- **Supply trips.** An NPC driver loads a truck at one stockpile, follows waypoints and unloads at another. Items are real and the source reserve is respected.
- **Recovery orders.** A driver collects a marked damaged vehicle and brings it to the base repair bay. A mechanic restores it using repair kits from the stockpile.
- **Ground vehicles in operations.** The tank, IFV, carrier, supply truck and recovery truck now appear in the planning terminal. Give an NPC driver a route or a hold position step and link it to infantry, aircraft and artillery. A player gunner does the shooting.
- The carrier and IFV move squads alongside command trucks. Soldiers ordered to follow you can board and dismount with panel buttons.

## Fixes

- **The IFF Configurator now binds placed equipment.** Shift+RMB on a HIMARS or any other vehicle, aircraft or UAV assigns it to your current team. Previously it opened the vehicle panel. The same works for radars, launchers, communication masts and siren relays.
- Equipment placed before you joined a team can now be handed to the team without rebuilding it.
- Fixed loading of NPC passengers when a vehicle is saved on a chunk border.

## Updating from dev148

Back up your world and replace the JAR on the server and on every client. Clients with an older build cannot join a 2.1.0-garrison-dev157 server.

# Included since dev148 (changes since 2.0.0)

## Infantry and command

- Hire soldiers, assign equipment and work, and manage them from a garrison post, tablet, or headquarters. Use separate Creative tabs for garrison items and small arms.
- Set up guard posts, patrols, checkpoint access and service assignments. Medics treat allies, mechanics repair assigned equipment, loaders carry compatible ammunition, and storekeepers deliver items.
- Train specialists in the academy. Track individual skills, qualifications, merit, and rank. Appoint AI or player officers and build a chain of command.
- Use the **G** field panel and local map for squad orders. Squads can defend, advance, cover, escort, or withdraw. Supported platoon and company orders assign distinct jobs to subordinate squads and show their reports.
- Optionally require specialist crews on supported vehicles and installations through **F8**. The rule is off by default and persists on the server.

## Bases and logistics

- Establish a field HQ with multiple functional modules. Use prepared templates or register work points in custom buildings. Place projects with a rotatable world projection. Assigned builders collect real materials and construct in stages.
- Set supply allowances and return a squad to base for ammunition, food, aid, and rest. Link bases and assign a storekeeper to carry real stock with a cargo filter and a protected source reserve.
- Carry squads in powered command trucks driven by NPCs. Passengers use individual seats. Stops check elevation, and cancellation and driver losses are handled across unloading and server restarts.

## Weapons and onboarding

- Added AK-74M, RPK, PM, AKS-74U, SVD, PKM, RPG-7, and Igla with original game integration, authored models and animations, HUD, and equipment renderers for players and NPCs.
- Compatible detachable magazines, reload and inspect actions, fire modes and fittings. Added marksman, grenadier, MANPADS operator and ammunition bearer roles.
- RPG grenades can damage terrain. Igla locks onto supported WarTech aircraft and drones. Airbursts cover hits and failed interceptions, and downed modular UAVs can smoke, char, and explode on impact.
- Added the bilingual 18-page Infantry Field Handbook, updated the recruitment and training costs, and shortened the training cycle.

[Player guide](GUIDE.en.md) · [Validation](VALIDATION.md) · [Список изменений RU](CHANGELOG.ru.md)
