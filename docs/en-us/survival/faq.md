---
author: Chosen_1st , maomaozhanshi
---

# FAQ

::: tip Tips
If you have any other questions, or find a problem not mentioned here, feel free to give us feedback (≧∀≦)
:::

## I. Login

### Q1: What is the server IP and what versions are supported?

**A:**

Server address: `Play.RSerene.com`

Minecraft Java Edition 26.4.1 is currently supported.

### Q2: Why can't I connect with a non-premium account?

**A:**

The server uses premium and external login authentication. Non-premium players need to register a <a href="https://littleskin.cn" target="_blank">LittleSkin</a> account first, and log in to the corresponding LittleSkin account in the game launcher before they can join the server.

Premium Minecraft accounts can connect directly with no extra steps.

### Q3: How do I use LittleSkin external login in PCL2?

**A:**

Follow the steps in the images below:

<div style="display:grid; grid-template-columns: 1fr; gap:16px; max-width:720px; margin:20px auto;">
First open the [LittleSkin](https://littleskin.cn) website
<img src="/images/2.png" style="width:100%;" />
<img src="/images/3.png" style="width:100%;" />
<img src="/images/4.png" style="width:100%;" />
<img src="/images/5.png" style="width:100%;" />
<img src="/images/6.png" style="width:100%;" />
<img src="/images/7.png" style="width:100%;" />
<img src="/images/8.png" style="width:100%;" />
<img src="/images/9.png" style="width:100%;" />
<img src="/images/10.png" style="width:100%;" />
</div>

::: tip Tips
Using HMCL is a bit simpler.

After registering a LittleSkin account and creating a game ID, open the HMCL account list, select LittleSkin on the left, and enter your game ID and password to log in.
:::

### Q4: What do I do if my skin doesn't show up after logging in?

**A:**

You can try the following steps in order:

1. If you are using a non-premium account, first confirm that you are properly logged in to your LittleSkin account.
2. Exit the game and refresh your skin in the launcher.
3. Install a universal skin patch.

LittleSkin website: [https://littleskin.cn](https://littleskin.cn)

### Q5: What should I do if network latency in my region is too high?

**A:**

You can try using a game accelerator and select a node related to "Minecraft China".

The server is also continuously optimizing its network routes, hoping to reduce latency and lag for players in different regions as much as possible.

### Q6: What should I do about high in-game latency?

**A:**

You can first check your own network:

1. Type `/ping` in game to check your current latency.
2. Try switching networks, for example using a mobile hotspot or a different broadband connection.

### Q7: What should I do if the screen goes black after joining, or the game crashes while loading?

**A:**

You can first check the following two things:

1. Confirm that the Minecraft version you are launching is correct.
2. Try temporarily disabling or uninstalling Mods and shaders, then rejoin the game.

## II. Server Mechanics & Rules

### Q1: Do I need to install a specified Mod to join the server?

**A:**

No. The server does not require players to install any Mod; the vanilla client is enough to play normally.

If you want, you can also install some Mods that only affect local display or usability without changing server gameplay.

### Q2: Does the server have microtransactions, VIP, or paid items?

**A:**

No. This server is purely non-profit, with no paid features of any kind and no VIP, paid items, or similar content.

Player donations are only used to cover server operating costs and do not grant flight, BUFF, or other in-game perks.

### Q3: Will the server world be reset periodically?

**A:**

There are currently no plans for periodic resets; the world will be kept long-term.

In special cases such as a major failure where save data needs to be handled, we will post a notice in the QQ group in advance and make backups.

### Q4: Is there a player limit?

**A:**

Yes, the current maximum is 40 players online.

If the server is full, you can wait on the skyblock server or try joining at another time. There is currently no paid capacity expansion option.

## III. Command-Related Questions

### Q1: How do I use the wooden hoe? How do I create a claim?

**A:**

To create a claim, you first need to select an area with the wooden hoe. The steps are as follows:

1. Find the lowest, outermost corner block of the area you want to claim, hold the wooden hoe and left-click to mark the first point (Pos1).
2. Find the opposite corner block, preferably the highest, outermost part of your house, hold the wooden hoe and right-click to mark the second point (Pos2).
3. Once both points are set, the cuboid region between them becomes your claim selection.

When selecting, it is recommended to leave a few extra blocks above and below the building so that areas such as the roof and basement are not left outside the claim.

Once you are happy with the selection, type:

`/res create <claim name>`

The system will automatically deduct the corresponding coins and create the claim.

For other claim commands, type `/res help`.

### Q2: How can I see who broke or placed a block?

**A:**

Players can use `/co i` to enable block record inspection mode.

- **Left-click a block**: view the block's break and place records.
- **Right-click a block**: view the item deposit and withdrawal records of a container.

When you are done, type `/co i` again to exit inspection mode.

### Q3: What if my claim is damaged by another player?

**A:**

If your claim has been damaged, please do not repair it or clean up the scene yourself; contact an admin or the server owner promptly.

After verifying the situation, the admin will handle the player involved as appropriate and arrange a rollback of the area.

## IV. Global Economy & Market Questions

### Q1: How do I earn coins?

**A:**

New players can earn coins by selling designated items to the system shop.

Type `/worthlist` to see the items currently supported for sale and their prices.

The server has no microtransaction channel, so coins cannot be obtained by recharging; they mainly come from in-game trading and resource gathering.

### Q2: What can I use coins for?

**A:**

Coins currently have the following main uses:

1. **Global market trading**: type `/gmp market gui` to open the global economy market, where you can buy or sell items listed by other players.
2. **Buying a claim**: after selecting an area with the wooden hoe, you can spend coins to create a claim and protect your builds and items.

### Q3: Why do I receive fewer coins after a transfer or a sale?

**A:**

This is the transaction fee setting of the server economy, as follows:

- **Player transfers**: a 3% fee is charged when using `/pay`.
- **Market trades**: a 5% fee is charged when listing and selling items on the global market.

The fees are mainly used to control currency circulation on the server and reduce inflation that may occur over long-term operation.

::: warning Note
Prices in the global economy market are set by players themselves, while system shop buyback prices are set uniformly by the server.

Market prices therefore change with player trading activity, which is normal (๑•́ω•̀๑)
:::

## V. Donations & Community

### Q1: What benefits do donations give? Will not donating affect gameplay?

**A:**

Donations are entirely voluntary and are mainly used to support the day-to-day operation and maintenance of the server.

Donations grant no in-game privileges and do not affect normal play. Whether you donate or not, all players can experience everything the server has to offer.

### Q2: Where should I report a Bug or a dispute with another player?

**A:**

You can report in-game Bugs, server issues, or disputes between players to the management team.

- **In-game feedback**: you can ask an online admin directly.
- **QQ group feedback**: join the official QQ group `902620497` and describe the problem you encountered in the group.

When giving feedback, please describe what happened as clearly as possible and attach screenshots where necessary, so the admin can understand the situation and handle it promptly.