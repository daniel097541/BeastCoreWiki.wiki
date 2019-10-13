# What is printer?
Printer mode is a tool for players that will allow them you print their schematics by paying just the costs of materials!

# How it works?
Whenever a player opens printer mode, his gamemode will be changed to creative (dont worry) and he will be charged automatically for every block he places (with configurable prices and shoguiplus hooks), he wont be able to break blocks and if there are nearby enemies, the printer mode will be automatically disabled!

# Features
* Inventory save: `saves the inventory of the player just before entering printer, in printer he wont have access to his survival inventory! He will get back his items when he turns off printer mode!`
* Shop GUI Plus prices: `You can hook into shop gui plus prices!`
* Essentials prices: `You can hook into essentials prices!`
* No Fall damage: `Disables fall damage for a configurable amount of time`
* No inventories: `Prevents players from opening inventories while they are in printer mode!`
* Command blacklist: `Block any command you want!`
* No item pickup: `Disables item pickup for players in printer!`
* No item throw: `Disables item throw for players in printer!`
* No teleport: `Blocks any teleport for players in printer!`
* No block break: `Player will only be able to break blocks that they placed on printer mode!`
* Iteractions blacklist: `Disables player interactions with other entities (frames, armor stands, villagers)` 

# Command
* /printer on/off : `Enable or disable printer!`

# Permission
bfc.printer.use


# Configuration
``` yaml
enabled: true
Settings:
  use-essentials-woths: false
  use-shop-gui-plus-woths: false
  nearby-enemy-radius: 32
  allow-printer-only-in-own-land: true
  no-fall-damage-on-printer-disable: true
  no-fall-damage-time: 30
  use-default-sell-system-if-others-fail: false
  Messages:
    you-cant-break-in-printer-mode: '&cYou cant break blocks in printer mode!'
    cant-teleport-in-printer-mode: '&cYou cant teleport while in printer mode!'
    cant-drop-items: '&cYou cant drop items in printer mode!'
    you-dont-have-money: '&cYou dont have enought money!'
    nearby-enemy: '&cThere is a nearby enemy!'
    you-cant-open-inventories: '&cYou cant open inventories while in printer mode!'
    block-is-not-in-shop: '&c(!)&4 The block you tried to place is not in the shop!'
    cant-place-that-block: '&c(!) &4You cannot place that block!'
    blocked-interaction: '&cYou tried to interact with a blacklisted block!'
    blocked-command: '&cThat command is blocked while in printer mode!'
    take-off-armor: '&cYou cant enter into printer mode if you are wearing an armour
      equipment!'
  blacklisted-blocks:
  - BEDROCK
  - DRAGON_EGG
  - MOB_SPAWNER
  interact-blacklisted-blocks:
  - ITEM_FRAME
  Blocked-All-Commands: true
  Blocked-Commands:
  - auction
  - ah
  - auctionhouse
  interact-blacklisted-entities:
  - ITEM_FRAME
  interact-blacklisted-items-in-hand:
  - MONSTER_EGG
  - EXP_BOTTLE
  disable-item-pickup: true
  deny-if-is-wearing-armour: true
  disable-blocks-with-inventory-inside: false
  allow-players-remove-blocks-placed-by-them-in-printer: true
  show-money-in-interval: true
  show-money-interval-in-seconds: 30
  allow-teleport: false
command:
  permission: bfc.printer.use
  no-permission-msg: '&c(!) &4You dont have permission!'
  enabled: true
  Messages:
    enabled: '&aPrinter enabled!'
    disabled: '&cPrinter Disabled!'
    format: '&eCommand use: &7/printer on/off'
    already-enabled: '&eYou have the printer mode already enabled!'
    already-disabled: '&eYou have the printer mode already disabled!'
    only-in-your-faction-land: '&cYou only can use printer in your factions land!'
    format-money: '&eCheck how much you spent using printer: &7/printer money'
    spent-using-printer: '&eYou spent &b{money} &a$ &ein printer mode!'

```