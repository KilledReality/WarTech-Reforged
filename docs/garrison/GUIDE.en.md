# WarTech Reforged 2.1.0 — Infantry & Garrisons

This guide covers the experimental **2.1.0-garrison-dev148** build. It requires Minecraft **1.12.2**, Forge **14.23.5.2860**, HBM NTM **Community Edition 2.6.1.0**, **MixinBooter 10.7**, and Java 8. Install one WarTech JAR and use the same build on the server and every client. Back up your world before updating. Install dependencies separately.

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

Prepare a driveable route, an appropriate stop elevation, room to dismount, power, and a separate qualified driver per vehicle. In the tablet, select **Units → Other orders → Transport**, bind up to four friendly command trucks, then set the destination X Y Z. Each truck has six passenger seats and one driver seat. Use driver waypoints for more complicated routes.

Once passengers have boarded, the trucks drive to the stop and unload them. Pausing brakes the vehicles. Cancelling begins safe unloading and handles members that load later. The manifest and driver losses persist across restarts. A wrong-height stop requires a route up or down to the requested level.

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

Isolated Survival scenarios, saved-state recovery, and a two-client dedicated-server run were tested. Long campaigns, full modpack load, and migration of a user's 2.0.0 world remain open. NPC work depends on loaded areas. Trucks require a prepared route and warehouse deliveries require a walkable path.

[Changelog](CHANGELOG.en.md) · [Validation](VALIDATION.md) · [Русское руководство](GUIDE.ru.md)
