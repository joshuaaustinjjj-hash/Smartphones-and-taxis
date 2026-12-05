# Smartphones & Taxis v2.1 (Fabric, Minecraft 1.20.1)

## Phones (own "Smartphones & Taxis" creative tab)
Right-click a phone to open it. Each phone has its own look, modelled loosely on a real-life style.

| Phone | Looks like | OS | Wallet | Saved places | Taxi fare |
|---|---|---|---|---|---|
| Brick Phone | an old green-screen handset | Classic | none (cash only) | 3 | 5 |
| BlockPhone | an iPhone-style phone | BlockOS | BlockPay | 8 | 3 |
| BlockPhone Pro | a bigger iPhone-style phone | BlockOS | BlockPay | 20 | 2 |
| SamStone | a Samsung-style phone | MineDroid | MinePay | 8 | 3 |
| SamStone Plus | a bigger Samsung-style phone | MineDroid | MinePay | 20 | 2 |
| BlockPhone Fold | a folding iPhone-style phone | BlockOS | BlockPay | 30 | 2 |
| SamStone Fold | a folding Samsung-style phone | MineDroid | MinePay | 30 | 2 |

**Folding phones** start folded (a normal-sized screen). Press **Unfold** under the screen to open a much wider
screen, which gives a much bigger GPS map; press **Fold** to close it again. Crafted from a BlockPhone Pro or a
SamStone Plus: `DID / IPI / DID` (D = diamond, I = iron ingot, P = the phone).

All recipes appear in the crafting table recipe book as soon as you join a world.

Fares are in emeralds and are multiplied by `fareMultiplier` in the config.

Recipes (I = iron ingot, G = glass pane, R = redstone, Q = quartz, L = lapis, D = diamond):
- Brick Phone `IGI / IRI / III`
- BlockPhone `IGI / QRQ / III`, BlockPhone Pro `DGD / QRQ / III`
- SamStone `IGI / LRL / III`, SamStone Plus `DGD / LRL / III`
- Taxi Stand `YYY / YSY / _I_` (Y = yellow dye, S = stick)

### BlockOS and MineDroid
Both have a home screen with app icons, a status bar, and their own back/home controls
(BlockOS: tap "< Home" or the bar at the bottom; MineDroid: the three buttons at the bottom).
Apps: **Maps**, **Taxi**, and the wallet app (**BlockPay** on BlockPhones, **MinePay** on SamStones).

### Maps (GPS)
A real terrain map around you (map colours with simple relief shading; roads are highlighted, preferred roads in
gold). You are the white dot with two dots for where you face, N is up.
- **Zoom** with + / - or the mouse wheel. Zoom goes much closer than before (8 blocks on the Pro phones).
- **Drag a pin** to move that place. A click without dragging makes it the active target (red).
- **Save here** stores where you stand; **At coords** (or the **...** button on a row) lets you type exact X / Y / Z
  and a name, or press "Use my position".
- The active target shows a dotted line on the map plus an arrow, name and distance; the same arrow also shows at
  the top of the screen while *any* phone in your inventory has an active target.
Waypoints are stored on the phone item.

### Roads app (settings in the phone)
Change the taxi road settings without touching the config file:
- **Mode** cycles Roads only / Prefer roads / Anywhere.
- **Preferred only** makes taxis use only preferred roads, unless there is no route on them (then any road).
- Tap a road block to mark it preferred (*), `x` removes it, **Add block under me** / **Add other-hand block** add one.
Settings are shared by the whole world, so only operators (or the owner in singleplayer) can edit; everyone else
sees them read-only. Changes are saved to `config/smartphones.json`.

### More apps
- **Notes**: up to 12 short notes (40 characters) stored on the phone.
- **Camera**: closes the phone, hides the HUD for a moment and saves a normal screenshot (to your `screenshots` folder);
  the app shows your four newest screenshots. This is client side only.
- **Rides**: receipts for your last 6 taxi rides (destination, fare, standard or premium).
- **Server** (operators): change fare multiplier, stand fare, taxi speed, wait time, premium fare, who may use phones
  and taxis, and the battery switch, all from the phone. Everyone else sees the values read-only.
- Home screen shows your coordinates and facing direction.
- **Wallet**: "Send to nearest player" gives emeralds from your wallet to the closest player within 10 blocks
  (they need a wallet phone with room). **Maps**: "Share with nearby player" on a place's edit screen sends it to them.

### Taxi types
The Taxi app has a **Standard / Premium** switch. Premium taxis are black, faster (`premiumSpeedMultiplier`) and cost
more (`premiumFareMultiplier`). Taxis honk when they arrive, and the phone call reports an expected wait.

### Battery (off by default)
Set `batteryEnabled` to true (or use the Server app). Phones in your inventory lose 1% every
`batteryMinutesPerPercent` minutes. A dead phone does not work until you right-click a **Phone Charger** with it.
Charger recipe: `ICI / IRI / III` (C = copper ingot).

### Flip phone
**SamStone Flip** (`DLD / IPI / DLD`, P = SamStone Plus, L = lapis) is a clamshell: closed it is small and shows a cover
screen with the time, coordinates, your target and battery; press **Open** to use it like a normal phone.

### Not included
Taxi radio and a wait-time sign were not built (the wait estimate is shown in chat instead). Anything that needs MTR
(stations, train times, route planner) is not part of this version.

### Guide app
Built-in help topics: getting started, maps, taxis, wallet, roads, taxi stand, road settings.

### Wallet (BlockPay / MinePay)
Add emeralds from your inventory to the wallet (+1, +8, +64, All) and withdraw them again. The balance lives on
the phone item, so if you lose the phone you lose the money. Taxi fares are taken from a phone wallet first,
then from loose emeralds in your inventory. The Brick Phone has no wallet.

### Taxi
- Call one from a phone's Taxi app ("Call taxi here", or pick a waypoint to ride to), or right-click a **Taxi Stand**.
- The fare is charged when you climb in, not when you call. Creative mode rides are free.
- Right-click the taxi to get in. If you called it from a stand (or have no destination yet), open a phone's Taxi
  app while riding and pick a waypoint; no extra fare.
- Get out and it pauses; get back in to continue. It drops you off as close as it can if it gets stuck.
- Taxis only operate in the Overworld.

## Roads (config)
`config/smartphones.json` is created the first time the game runs.

- `roadBlocks`: block ids (or `#tags`) that count as road. Defaults: dirt path, gravel, cobblestone, stone bricks,
  polished andesite, smooth stone, and gray / light gray / black concrete.
- `roadMode`:
  - `PREFER_ROADS` (default): taxis start on a nearby road and follow roads when they can, driving over open
    ground for the rest.
  - `ROADS_ONLY`: taxis only start on, and drive along, roads (plus the last few blocks to you).
  - `ANYWHERE`: roads are ignored.
- `roadSearchRadius` (48): how far a taxi may start from you or the stand, looking for a road.
- `roadSnapRadius` (6): how close to a road you or the destination must be for a taxi to leave the road for the
  last stretch.
- `phoneAccess` / `taxiAccess`: `EVERYONE` (default) or `OPERATORS`. Limits who can use phones at all, and who can
  call taxis (phone Taxi app and Taxi Stand). In singleplayer the world owner always counts as an operator.
- `roadEditPermissionLevel` (2): operator level needed to change road settings in the Roads app (0 = everyone, 4 = owner only).
- `preferredRoadBlocks`: road blocks taxis favour (gold on the map). `preferredOnly`: stick to them unless there is
  no route on them. `nonPreferredPenalty` (3.0): extra route cost for other roads when preferred ones exist.
- `maxRoadSearchNodes` (30000): CPU limit for route planning.
- `premiumFareMultiplier` (2.0), `premiumSpeedMultiplier` (1.4), `batteryEnabled` (false), `batteryMinutesPerPercent` (3.0).
- `fareMultiplier`, `standFare`, `taxiSpeed`, `taxiWaitSeconds`, `maxWalletBalance`.

A road tile is a road block with two blocks of clear space above it (so a path with a roof or fence over it
won't work). Pickup spots must be on the surface (open to the sky).

In-game commands (operators):
- `/smartphones road add` / `remove`: add or remove the block you are standing on.
- `/smartphones road list`: show road mode and blocks.
- `/smartphones reload`: re-read the config file.

## Optional: MTR Traffic Addon
If the MTR Traffic Addon is installed, the Roads app shows "MTR Traffic Addon found" and the Guide has a topic about it.
The mod also adds a simple taxi car, `smartphones_taxi`, to the addon's vehicle list (data files only, nothing is
loaded without the addon). In the addon's Traffic Dashboard, open a spawn connector's Vehicle Pool and add it.
If the car appears sideways, change `rotation` in `assets/smartphones/traffic_models/smartphones_taxi.json`
to `[0, 90, 0]` or `[0, -90, 0]`. These cars are ambient traffic only; they can't be called with a phone.
The addon's mod id is not documented, so detection checks `mtr-traffic-addon`, `mtr_traffic_addon` and `mta`.

## Build
Requires JDK 17+ and Gradle 8.12+ (or copy `gradle/`, `gradlew`, `gradlew.bat` from the Fabric example mod).

    ./gradlew build

The jar is `build/libs/smartphones-and-taxis-2.1.0.jar` (ignore the `-sources` jar).
Needs Fabric API 0.92.2+1.20.1 or newer for 1.20.1.

## Where things are
- Phone models, OS, wallet, fares: `PhoneModel.java`
- Phone UI and the two OS looks: `client/PhoneScreen.java`
- Taxi behaviour: `TaxiEntity.java`, `RoadNavigator.java`, `TaxiService.java`
- Wallet logic: `PaymentService.java`
- Config: `ModConfig.java`
