
# Basic Settings

## Basic Server Information

- **Server address**: `Play.RSerene.com` (you can also type `/server Survival` on another RSerene server to join).
- **Server core**: [Lophine](https://GitHub.com/LophineLabs/Lophine).
- **Client compatibility**: clients from version 1.8 ~ 26.3 are supported.
- **Recommended client version**: 26.3.
- **Player count and difficulty**: up to 40 players online at the same time, with the difficulty set to Hard.
- **View distance settings**: view distance 16, simulation distance 12.
- **Sleep mechanic**: night time speeds up when 30% of online players are in bed. The server uses the original plugin [NoPhantomSleep](https://GitHub.com/Rain-Serenity/NoPhantomSleep); right-clicking a bed at night skips the whole night without spawning phantoms.
- **Keep inventory on death**: enabled; you will not lose the items in your inventory when you die.

## World and Survival Systems

### 1. Teleportation and Homes

The server provides several common teleportation commands to help you travel between locations, and you can also set your own homes.

- **Common commands**:
    - `/back`: return to your previous location.
    - `/dback`: return to your death location.
    - `/home`: return home.
    - `/homes`: view your set homes.
    - `/sethome`: set a home.
    - `/removehome`: delete a home.
    - `/spawn`: return to the spawn point.
    - `/tpa`: send a teleport request to another player.
    - `/tpahere`: invite another player to teleport to you.
    - `/rtp`: random teleport.

- **Usage limits**:
    - Each player can set up to 8 homes.
    - A `/tpa` request stays valid for 60 seconds.
    - After using `/rtp`, you must wait 10 minutes before using it again; the random landing point lies 3200 ~ 32000 blocks from the center of the Overworld.

- **Teleport protection**: you get 5 seconds of invulnerability after teleporting. However, breaking blocks or interacting with blocks during this time ends the protection early.

### 2. Claims

The server provides a claim system. Players can buy claims and configure permissions to protect their builds and items.

**Basic claim parameters:**

| Item                   | Value               |
|:-----------------------|:--------------------|
| Max claims             | 8 claims            |
| Max size per claim     | 512 × 512 × 256     |
| Height range           | -64 ~ 320           |
| Spacing between claims | At least 8 blocks   |
| Selection / info tool  | Wooden hoe / String |
| Price per block        | 0.05 coins          |

**Permissions and usage rules:**

- **Default permissions**: PVP is disabled inside claims by default, but explosions are enabled by default. Claim owners can adjust individual permissions as needed.
- **Adding trusted players**: use `/res padd` to grant other players build, break, container, and interaction permissions, but this does not grant PVP or fire-starting permissions.
- **Full trust**: to grant complete management permissions, use `/res pset <ID> admin true`.
- **Unavailable permissions**: flight, jump height, keeping inventory/XP, backups, time and weather, healing, and claim chat cannot be enabled, even with claim admin permission.
- **Trading rules**: renting and selling claims is disabled, and deleting a claim does not refund the coins spent on it.

### 3. Economy

The server has a basic economy system. Players can obtain coins through player-to-player trading, the global market, and system buybacks.

**Currency and transfers:**

- **Currency symbol**: `￥`.
- **Starting balance**: new players receive 100 coins when they join the server.
- **Balance limit**: there is no upper limit, and decimals are supported.
- **Transfer fee**: a 3% fee is charged on `/pay` transfers, paid additionally by the sender.

**Global market:**

Use `/gmp market gui` to open the global market and trade items with other players. A 5% tax is charged on every transaction.

**System buyback:**

- Use `/sell gui` to open the buyback menu.
- Place sellable items in the menu; they are sold automatically when you close it.
- Repairing items is free.
- When scrapping a machine, part of its materials is refunded.

**Items the system shop buys:**

| Item                | Price | Item                   | Price   |
|:--------------------|:------|:-----------------------|:--------|
| Raw Copper          | 0.60  | Emerald Ore            | 25.00   |
| Raw Iron            | 1.20  | Heart of the Sea       | 50.00   |
| Raw Gold            | 1.60  | Netherite Ingot        | 90.00   |
| Coal Ore            | 2.80  | Block of Diamond       | 108.00  |
| Block of Raw Copper | 5.40  | Enchanted Golden Apple | 200.00  |
| Block of Raw Iron   | 10.80 | Deepslate Coal Ore     | 250.00  |
| Diamond             | 12.00 | Deepslate Emerald Ore  | 680.00  |
| Block of Raw Gold   | 14.40 | Heavy Core             | 2500.00 |

::: tip Note
System shop selling prices are still being adjusted. If you find a price unreasonable or have other suggestions, feel free to give feedback to the management team.
:::

### 4. Chat System

The server uses a single chat channel for easy communication between players. To reduce spam and excessive chat messages, the chat system has the following restrictions:

- **Message cooldown**: you must wait 2 seconds after each message.
- **Message length**: a single message can contain at most 100 characters.
- **Quick showcase**:
    - `[inv]`: show your own inventory.
    - `[ender]`: show your own Ender Chest.
    - `[item]`: show the item currently in your hand.
- **Mute restrictions**: while muted, chat-related commands such as `/me`, `/tell`, and `/msg` cannot be used either.

## Throttling Settings

To prevent excessive numbers of entities in some regions from affecting server performance, the core sets count and processing-frequency limits for certain entities.

This mechanism has two parts: **ticks processed per tick (limit)** and **maximum existing count (removal)**. They control how often entities are processed and the upper limit on their count, respectively.

### 1. Ticks Processed per Tick (limit)

`limit` controls the maximum number of entities of a certain type that can be processed per tick within a single Folia region.

- **Trigger**: throttling starts when the number of entities of that type in the region exceeds `limit`.
- **Behavior**: only the specified number of entities is processed each tick; the remaining entities have their processing skipped for that tick.
- **Simple example**: suppose `limit = 100` and there are 300 entities of the same type in the region; at most 100 are processed per tick. With an even distribution, each entity is processed once every 3 ticks on average.

### 2. Maximum Existing Count (removal)

`removal` limits the maximum number of entities of a certain type that may exist within a single Folia region.

- **Trigger**: removal starts when the number of entities of that type in the region exceeds `removal`.
- **Removal behavior**: the core removes the earliest spawned entities first until the count drops below `removal`.
- **Purpose**: to prevent entities from piling up indefinitely in the same region and reduce the memory usage and computation load caused by excessive entities.

### 3. Specific Settings

The following are the current processing frequencies and count limits set for different entities:

| Entity           | Ticks processed per tick (limit) | Maximum existing count (removal) |
|------------------|----------------------------------|----------------------------------|
| Zombified Piglin | 100                              | 400                              |
| Blaze            | 80                               | 320                              |
| Magma Cube       | 80                               | 320                              |
| Slime            | 100                              | 400                              |
| Ghast            | 20                               | 80                               |
| Witch            | 60                               | 240                              |
| Wither Skeleton  | 80                               | 320                              |
| Enderman         | 60                               | 240                              |
| Drowned          | 80                               | 320                              |
| Guardian         | 80                               | 320                              |
| Zombie           | 120                              | 480                              |
| Skeleton         | 120                              | 480                              |
| Creeper          | 100                              | 400                              |
| Spider           | 100                              | 400                              |
| Endermite        | 20                               | 80                               |
| Pig              | 120                              | 480                              |
| Cow              | 120                              | 480                              |
| Sheep            | 120                              | 480                              |
| Chicken          | 150                              | 600                              |
| Rabbit           | 80                               | 320                              |
| Horse            | 30                               | 120                              |
| Wolf             | 30                               | 120                              |
| Cat              | 30                               | 120                              |
| Ocelot           | 10                               | 40                               |
| Parrot           | 10                               | 40                               |
| Villager         | 100                              | 200                              |
| Iron Golem       | 60                               | 240                              |
| Dropped Item     | 300                              | 1200                             |
| Experience Orb   | 300                              | 1200                             |
| Armor Stand      | 120                              | 480                              |
| Item Frame       | 400                              | 480                              |
| Glow Item Frame  | 400                              | 480                              |
| Boat             | 60                               | 240                              |
| Minecart         | 60                               | 240                              |
| TNT              | 60                               | 240                              |
| Arrow            | 120                              | 480                              |
| Snowball         | 120                              | 480                              |
| Firework Rocket  | 60                               | 240                              |
| Ender Pearl      | 20                               | 80                               |
| Falling Block    | 60                               | 240                              |
