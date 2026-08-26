## General Structure

Trade data files are JSON files structured like this:

```json
{
  "tiers": [
    {
      "groups": [
        {
          "num_to_select": 2,
          "trades": [
            {
              // Tier 1 - Trade 1
            },
            {
              // Tier 1 - Trade 2
            }
          ]
        }
      ],
      "total_exp_required": 0
    },
    {
      "groups": [
        {
          "num_to_select": 1,
          "trades": [
            {
              // Tier 2 - Trade 1
            },
            {
              // Tier 2 - Trade 2
            }
          ]
        }
      ],
      "total_exp_required": 10
    }
  ]
}
```

Each villager profession can have different trades. Trades are organized into tiers that villagers unlock by gaining trader experience and leveling up.

Each tier contains:

| Parameter | Type | Description | Mandatory |
|---|---|---|---|
| `groups` | List of trade groups | The trade groups available in this tier. | Yes |
| `total_exp_required` | Non-negative integer | The total trader experience required to unlock this tier. | Yes |

Each trade group contains:

| Parameter | Type | Description | Mandatory |
|---|---|---|---|
| `num_to_select` | [NumberProvider](https://minecraft.fandom.com/wiki/Loot_table#Number_Providers) | Determines how many trades are selected from the group. A constant number can be used directly. | Yes |
| `trades` | List of trades | The trades from which the group selects. | Yes |

## Trade Structure

| Parameter | Type | Description | Mandatory |
|---|---|---|---|
| `cost_a` | [LootPoolEntry](https://minecraft.fandom.com/wiki/Loot_table#Entry_provider) | The first item that the player must give to the villager. | Yes |
| `cost_b` | [LootPoolEntry](https://minecraft.fandom.com/wiki/Loot_table#Entry_provider) | An optional second item that the player must give to the villager. | No |
| `result` | [LootPoolEntry](https://minecraft.fandom.com/wiki/Loot_table#Entry_provider) | The item that the villager gives to the player. | Yes |
| `price_multiplier` | [NumberProvider](https://minecraft.fandom.com/wiki/Loot_table#Number_Providers) | Controls how much the first item's price changes with demand. | No, default: `0.2` |
| `trader_experience` | [NumberProvider](https://minecraft.fandom.com/wiki/Loot_table#Number_Providers) | The amount of trader experience awarded by the trade. This experience is used to unlock higher tiers. | No |
| `max_uses` | [NumberProvider](https://minecraft.fandom.com/wiki/Loot_table#Number_Providers) | The number of times the trade can be used before it is disabled and must be refreshed. | No, default: `12` |
| `conditions` | List of [LootConditions](https://minecraft.fandom.com/wiki/Loot_table#Conditions) | Conditions that control whether the trade is available. | No |
| `reference_providers` | Map&lt;String, [NumberProvider](https://minecraft.fandom.com/wiki/Loot_table#Number_Providers)&gt; | Defines named number providers that can be accessed with `villagerconfig:reference`. Primarily used to reproduce more complex vanilla trades. | No |
| `reward_experience` | Boolean | Whether using the trade rewards the player with experience. | No, default: `true` |
| `double_trade_price_enchantments` | Enchantment ID or list of enchantment IDs | Enchantments that can affect the price when present in the offered item's `stored_enchantments` component. Matching enchantments double the `additional_trade_cost` transient component. | No |

A single enchantment can be specified as a string:

```json
{
  "double_trade_price_enchantments": "minecraft:mending"
}
```

Multiple enchantments can be specified as a list:

```json
{
  "double_trade_price_enchantments": [
    "minecraft:mending",
    "minecraft:unbreaking"
  ]
}
```

## Custom Number Providers

VillagerConfig provides the following additional number-provider types.

### `villagerconfig:add`

Adds the values produced by all entries in `addends`.

```json
{
  "type": "villagerconfig:add",
  "addends": [
    2,
    3
  ]
}
```

| Parameter | Type | Mandatory |
|---|---|---|
| `addends` | List of NumberProviders | Yes |

### `villagerconfig:multiply`

Multiplies the values produced by all entries in `factors`.

```json
{
  "type": "villagerconfig:multiply",
  "factors": [
    2,
    3
  ]
}
```

| Parameter | Type | Mandatory |
|---|---|---|
| `factors` | List of NumberProviders | Yes |

### `villagerconfig:reference`

Retrieves a named provider from the trade's `reference_providers` map.

```json
{
  "type": "villagerconfig:reference",
  "id": "example"
}
```

| Parameter | Type | Mandatory |
|---|---|---|
| `id` | String | Yes |

## Custom Loot Functions

### `villagerconfig:enchant_randomly`

Randomly enchants an item using the configured enchantments and level providers.

| Parameter | Type | Mandatory |
|---|---|---|
| `include` | List of enchantment IDs | No |
| `exclude` | List of enchantment IDs | No |
| `min_level` | NumberProvider | No |
| `max_level` | NumberProvider | No |
| `conditions` | List of LootConditions | No |

### `villagerconfig:set_dye`

Sets or adds dye colors to an item.

| Parameter | Type | Mandatory |
|---|---|---|
| `dye_colors` | List of dye colors | No |
| `add` | Boolean | No |
| `conditions` | List of LootConditions | No |

> **Note:** Villager trades that have already been generated won't change after applying the data pack. Only newly generated villagers receive the new trades.