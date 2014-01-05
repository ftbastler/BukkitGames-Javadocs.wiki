# Tutorial for the cornucopia
Create a new file called `cornucopia-items.yml` in  the folder `/plugins/BukkitGames/`. In there you can list all items that should be put in the corncucopia. It could look like this:
```yaml
# --- Example for corncuopia-items.yml ---
# Each item must have a unique name (item1, item2, ...)

item1:
      ==: org.bukkit.inventory.ItemStack
      type: WOOD_SWORD
      amount: 1
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: "Sword of Punch"
        lore:
          - "Hit them, baby!"
        enchants:
          KNOCKBACK: 1
item2:
      ==: org.bukkit.inventory.ItemStack
      type: CARROT_ITEM
      amount: 2
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: 
        lore:
          - "Healthy food for tributes."
        enchants: 
item3: 
      ==: org.bukkit.inventory.ItemStack
      type: ROTTEN_FLESH
      amount: 1
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: 
        lore: 
        enchants: 
```


# Tutorial for the feast
Create a new file called `feast-items.yml` in  the folder `/plugins/BukkitGames/`. In there you can list all items that should be put in the feast. It could look like this:
```yaml
# --- Example for feast-items.yml ---
# Each item must have a unique name (item1, item2, ...)

item1:
      ==: org.bukkit.inventory.ItemStack
      type: ARROW
      amount: 35
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: 
        lore:
        enchants: 
item2:
      ==: org.bukkit.inventory.ItemStack
      type: DIAMOND_SWORD
      amount: 1
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: 
        lore:
        enchants: 
          DAMAGE_ALL: 2
item3: 
      ==: org.bukkit.inventory.ItemStack
      type: IRON_CHESTPLATE
      amount: 1
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: 
        lore: 
        enchants: 
item4: 
      ==: org.bukkit.inventory.ItemStack
      type: GOLDEN_APPLE
      amount: 2
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: 
        lore: 
        enchants: 
```
