# Trade Factories
Trade Factories are used in Minecraft's internal code, to determine what trades a villager should have. There are currently 10 Trade Factories in vanilla, which are used to create all vanilla trades. This article will explain how these and our custom Trade Factories, which are a lot more powerful work, and how you can use them to create your own custom trades.

## BuyForOneEmeraldFactory
This is one of the basic vanilla trades that is used by most vanilla trades and allows you to create trades, where the player inputs `price` amount of items and receives one emerald in return.
### Example
```json
{
  "buy": "minecraft:wheat",
  "price": 20,
  "maxUses": 16,
  "experience": 2,
  "multiplier": 0.05,
  "type": "BuyForOneEmeraldFactory"
}
```
![](https://i.imgur.com/v4N0ivZ.png)

## SellItemFactory
This factory is the opposite `BuyForOneEmeraldFactory` and allows the player to buy `count` amount of items for one emerald.
### Example
```json
{
  "sell": {
    "id": "minecraft:bread",
    "count": 1
  },
  "price": 1,
  "count": 6,
  "maxUses": 16,
  "experience": 1,
  "multiplier": 0.05,
  "type": "SellItemFactory"
}
```
![](https://imgur.com/k0A5Ash.png)

## SellSuspiciousStewFactory
In vanilla, SellSuspiciousStewFactory is used for creating the farmer's suspicious stew trades.
### Example
```json
{
  "effect": "minecraft:night_vision",
  "duration": 100,
  "experience": 15,
  "multiplier": 0.05,
  "type": "SellSuspiciousStewFactory"
}
```
![](https://imgur.com/eDUpAf9.png)

## ProcessItemFactory
This factory allows you to create trades that convert one item to another item for the cost of `price` emeralds.
### Example
```json
{
  "secondBuy": {
    "id": "minecraft:cod",
    "count": 1
  },
  "secondCount": 6,
  "price": 1,
  "sell": {
    "id": "minecraft:cooked_cod",
    "count": 1
  },
  "sellCount": 6,
  "maxUses": 16,
  "experience": 1,
  "multiplier": 0.05,
  "type": "ProcessItemFactory"
}
```
![](https://imgur.com/K48XYWs.png)

## SellEnchantedToolFactory
This is used by a couple of trades in vanilla to generate trades with various random enchantments.
### Example
```json
{
  "tool": {
    "id": "minecraft:fishing_rod",
    "count": 1,
    "tag": "{Damage:0}"
  },
  "basePrice": 3,
  "maxUses": 3,
  "experience": 10,
  "multiplier": 0.2,
  "type": "SellEnchantedToolFactory"
}
```
![](https://imgur.com/uiizu6K.png)

## TypeAwareBuyForOneEmeraldFactory
This factory allows you to generate trades depending on the profession of the villager.
### Example
```json
{
  "map": {
    "plains": "minecraft:oak_boat",
    "taiga": "minecraft:spruce_boat",
    "snow": "minecraft:spruce_boat",
    "desert": "minecraft:jungle_boat",
    "jungle": "minecraft:jungle_boat",
    "savanna": "minecraft:acacia_boat",
    "swamp": "minecraft:dark_oak_boat"
  },
  "count": 1,
  "maxUses": 12,
  "experience": 30,
  "type": "TypeAwareBuyForOneEmeraldFactory"
}
```
![](https://imgur.com/mmn7VQm.png)

## SellPotionHoldingItemFactory
This factory is used by the fletcher to create potion arrow trades.
### Example
```json
{
  "sell": {
    "id": "minecraft:tipped_arrow",
    "count": 1
  },
  "sellCount": 5,
  "price": 2,
  "maxUses": 12,
  "experience": 30,
  "secondBuy": "minecraft:arrow",
  "secondCount": 5,
  "priceMultiplier": 0.05,
  "type": "SellPotionHoldingItemFactory"
}
```
![](https://imgur.com/6lpULY5.png)

## EnchantBookFactory
This trade is used by the librarian to create its enchanted book trades. The `experience` variable does not affect the level of the enchantments.
### Example
```json
{
  "experience": 1,
  "type": "EnchantBookFactory"
}
```
![](https://imgur.com/SitNJ5t.png)

## SellMapFactory
This is a special factory used by the cartographer to create explorer maps, which can be used to find certain structures.
### Example
```json
{
  "price": 13,
  "structure": "minecraft:monument",
  "iconType": "MONUMENT",
  "maxUses": 12,
  "experience": 5,
  "type": "SellMapFactory"
}
```
![](https://imgur.com/IIjRJ6o.png)

## SellDyedArmorFactory
This factory is only used by the fletcher and creates randomly colored armor pieces.
### Example
```json
{
  "sell": "minecraft:leather_leggings",
  "price": 3,
  "maxUses": 12,
  "experience": 1,
  "type": "SellDyedArmorFactory"
}
```
![](https://imgur.com/GbQT9tc.png)