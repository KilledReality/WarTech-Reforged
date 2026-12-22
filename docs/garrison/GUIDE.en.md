# WarTech Reforged 2.1.0 — Garrisons, Infantry & Vehicles

This guide covers the experimental **2.1.0-garrison-dev157** build. It requires Minecraft **1.12.2**, Forge **14.23.5.2860**, HBM NTM **Community Edition 2.6.1.0**, [**MixinBooter 10.7**](https://www.curseforge.com/minecraft/mc-mods/mixin-booter/files/7049694), and Java 8. Install one WarTech JAR and use the same build on the server and every client. Back up your world before updating. Install dependencies separately.

## Your first squad

1. Craft the **Infantry Field Handbook** from a book and paper and right-click to open its 18 pages. The handbook and NPC spawn cards are available in the **WarTech: Garrison and infantry** Creative tab. Weapons and ammunition have their own **WarTech: Infantry weapons** tab.
2. Place a garrison post or field HQ. Open **Home → Recruiting** and use a contract. A contract costs paper, an emerald, an iron ingot, bread, and leather. Leave clear space on solid ground for the recruit. Equip Survival recruits with your own weapons and supplies.
3. Right-click a friendly soldier or select their card on the tablet. Put the gun in the weapon slot. Magazines, food, and consumables go into personal supplies. The cargo slot shows what the NPC is currently carrying.
4. Open **Units → Create**, add soldiers, appoint a commander, and bind a supply base. For a first mission, choose **Task → Defend**, pick a point on the local map, review the order, then send it. Exact coordinates and task settings are available from the task screen.
5. With the tablet in your main hand, look at a friendly soldier and press **G**. The field panel gives orders and reports on the selected unit. Keys can be rebound in Minecraft Controls.

## Bases, builders, and supplies

A field HQ works inside a custom building. Bind a nearby chest and set work and rest points. Presets include barracks, checkpoints, guard posts, depots, infirmaries, workshops, construction yards, field kitchens, training buildings, vehicle parks, and signal posts. Checkpoints need a guard and wired gates. Medical care and repairs need staff and supplies.

Choose a project from the base menu and select **Place in world**. Point the translucent projection at your site and press **R** to rotate it. Left-click once to pin the site and again to confirm. For Survival work, assign a builder, provide a tool, and stock the linked inventory. Builders collect materials and place blocks over time. Orders can be prioritized, paused, resumed, or cancelled. Multiple projects can run with available builders.

Open **Base → Links and supply** to select a parent base, save the link, and assign a storekeeper to the route. **Cargo** cycles through stock items or allows all items. **Keep** reserves the chosen amount of each selected item at the source. It defaults to eight. Storekeepers carry up to eight items per trip, subject to available destination capacity at pickup. Changing a stockpile or link stops the previous route and leaves any cargo with the NPC. Reassign routes made before dev148 to apply these rules. Delivery requires a walkable path between loaded stockpiles.

Set ammunition, food, medical, and repair allowances on the squad page. **Return and prepare** sends the unit back to its base for supplies, treatment, and rest. The unit screen reports individual issues, available supplies, and blockers.

## Training, ranks, and orders

Assign an instructor and set stock, classroom, and practice points for the academy. Enrolment consumes paper and bread. Theory, practice, and exam take 20, 50, and 20 seconds of active instruction. Up to four students can train at once. Some qualifications also need equipment, additional supplies, or a suitable practice site.

A personnel file shows skills, rank, certifications, and merit. Training builds proficiency. Successful service and combat activity award their respective merits. A commander can promote a soldier once the requirements are met.

Infantry supports defend, advance, cover, escort, and withdraw orders. A squad holds 1–16 soldiers. Attach squads to a platoon or company and appoint commanders at each level to issue a shared order. The advance template assigns covering, advancing via an intermediate point, and reserve roles where the formation has enough squads. The overview shows the roles and reports. The headquarters also supports manual planning with dependencies.

## Transport

Prepare a driveable route, an appropriate stop elevation, room to dismount, power, and a separate qualified driver per vehicle. In the tablet, select **Units → Other orders → Transport**, bind up to four friendly vehicles, then set the destination X Y Z. Command trucks, 8×8 carriers and tracked IFVs all work. Each has six passenger seats and one driver seat. Use driver waypoints for more complicated routes.

Once passengers have boarded, the trucks drive to the stop and unload them. Pausing brakes the vehicles. Cancelling begins safe unloading and handles members that load later. The manifest and driver losses persist across restarts. A wrong-height stop requires a route up or down to the requested level.

## Ground vehicles

Vehicle kits are made on a regular crafting table and listed in JEI. Right-click level, open ground to deploy one, open its panel and fit a battery. From inside, **V** opens the panel and **B** toggles the parking brake.

| Vehicle | Recipe | Crew and cargo |
| --- | --- | --- |
| 6×6 Supply Truck | 6 iron blocks, glass pane, chest, redstone block | Driver, 9 cargo slots |
| 6×6 Recovery Truck | 6 iron blocks, iron bars, piston, redstone block | Driver, tow cable, repair kit slot |
| 8×8 Armoured Carrier | 6 iron blocks, iron bars, chest, redstone block | Driver, gunner, 6 soldiers |
| Tracked IFV | 6 iron blocks, piston, hopper, redstone block | Driver, gunner, 6 soldiers |
| Bastion heavy tank | 6 iron blocks, tracked IFV kit, dispenser, redstone block | Driver and gunner |

**Gunnery.** The carrier uses 7.62 rounds, the IFV uses the 30 mm belt and the tank uses tank shells. An iron ingot, gunpowder and paper make four shells. Take the **Gunner** seat, aim with the mouse and left-click to fire. An amber reticle means the turret is still turning, power or ammunition is missing, or the ramp is open.

**Infantry.** Order soldiers to follow you, open the ramp and press **Board infantry**. Close the ramp before driving or firing.

**Tank tracks.** The panel shows their condition. A broken track stops the tank. Get out and right-click it with a repair kit, or assign a mechanic.

**Towing by hand.** Park the recovery truck ahead of an empty allied vehicle, press **Attach cable** and drive forward. **Repair vehicle** uses one kit and restores up to 10% health.

## Supply trips

1. Link two bases under **Base → Links and supply** at the receiving base. Stockpiles can be up to 192 blocks apart.
2. Park a charged, empty 6×6 within 10 blocks of the source stockpile. Select an available driver in the tablet and bind the truck with **Look at vehicle**.
3. Add up to 16 road points with **Waypoint here**. The last must be within seven blocks of the receiving stockpile and level with it.
4. In **Links and supply**, choose the cargo and reserve, then press **Dispatch supply truck**. Each dispatch is one trip.

The truck waits if the road is blocked or the stockpile is full. Cancelling frees the driver and leaves the cargo in the truck.

## Recovery and repair

1. Open **Base → Recovery and repair**, stand on open ground within eight blocks of headquarters and press **Set bay here**. Assign a mechanic and put repair kits in the base stockpile.
2. Park a charged recovery truck in the bay with its **rear facing the road** and bind it to a driver.
3. Go to the damaged, empty vehicle and use **Mark vehicle in sight** under the additional orders. The range is up to 192 blocks.
4. Add waypoints from the bay. Put the first behind the recovery truck and the last 6–9 blocks short of the vehicle, level with it.
5. Press **Dispatch wrecker** at headquarters. The mechanic uses one kit per 10% health. Each base runs one recovery at a time.

## Vehicles in operations

Open **Operations** at the planning terminal, select a vehicle with an assigned driver and add a **Transit route** or **Hold position** step. Points can be up to 48 blocks apart, with up to 192 blocks in total and seven optional waypoints. The **After step completion** trigger links the step to infantry, aircraft or artillery. Pausing stops the vehicle. Cancelling frees it once the driver has dismounted. NPC crews do not fire on headquarters orders, so shooting needs a player in the gunner seat.

## Team binding with the IFF Configurator

Hold the **IFF Configurator** and press **Shift+RMB** on a vehicle, aircraft, UAV, radar, launcher, communication mast or siren relay. It joins your current team. A plain right-click opens the panel.

You can bind unclaimed equipment and your own personal equipment placed before you joined a team. Only a server operator can move another team's equipment. Unload the crew, stop the vehicle and finish its task first.

## Weapons and crews

The arsenal includes the **AK-74M, RPK, PM, AKS-74U, SVD, PKM, RPG-7, and Igla**. Default controls:

| Action | Key |
| --- | --- |
| Fire and aim | Left and right mouse |
| Swap magazine or load launcher | R |
| Remove a magazine or return an unused round | Alt+R |
| Compatible fittings | H |
| Fire mode where supported | Comma |
| Inspect, cancel action, bipod | V, X, N |

Check ammunition compatibility in JEI. Survival weapons are crafted empty. The RPG-7 fires a grenade with an in-game explosion. The Igla locks onto compatible WarTech aircraft and drones when a visible target stays in the sights. Players can override IFF manually. Defensive settings and countermeasures still apply.

**F8** opens the menu with Discord, Ko-fi, and the server's **Required specialist crew** rule, which defaults to off. When enabled, relevant artillery, MLRS, air defence, radar and command systems, and manned aircraft require the appropriate specialists. Unmanned systems and offensive missile launches retain their normal remote controls and launch conditions.

## Validation scope

Isolated Survival scenarios, saved-state recovery, worlds continued from the public dev148 and dev156 builds, two-client sessions and a dedicated server with a large modpack were tested. Long campaigns, heavy load with many players and migration of a user's 2.0.0 world remain untested. NPC work depends on loaded areas. Vehicles require a prepared route and storekeepers require a walkable path.

[Changelog](CHANGELOG.en.md) · [Validation](VALIDATION.md) · [Русское руководство](GUIDE.ru.md)
