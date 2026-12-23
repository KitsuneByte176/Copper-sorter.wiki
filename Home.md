Welcome to the Copper-sorter wiki!


# CopperSorter User Manual

## About this manual

This manual explains how to set up and use CopperSorter, a plugin that turns copper 
golems into an automatic storage team. It is written for two groups of readers: server 
owners, who set things up, and players, who use the menu to get their items. Commands 
marked (ops) need the permission coppersorter.admin, which operators have by default.

Everything below describes version 3.2.0. The plugin is an early beta, so read the Safety 
section at the end before you use it on a world you care about.

## 1. What CopperSorter does

CopperSorter watches a storage room that you mark out. Copper golems inside that 
room:

* empty messy chests and put every item in the right chest
* bring you items when you ask, either to you or to an output chest
* craft items, compress ingots into blocks and smelt ore
* keep restock chests full and move extra items to a surplus chest
* walk out to a farm and fetch items when storage runs low

You control all of it with the /sorter command, with chest names, or with menus. You never 
need to edit a config file.

## 2. Before you start

What you need

* A Paper/bukkit/purpur-based server running Minecraft 26.3. The plugin does not work on Spigot, 
  Fabric or Forge.(fork for fabric,forge,neoforge comming soon)
* Copper golems, built from a copper block with a carved pumpkin on top
* remove the copper chest form the room otherwise they might jsut look for copper chest and this plugin might not work
* Operator rights to set things up.

## Install 

1. Stop the server.
2. Copy CopperSorter-3.2.0.jar into the plugins folder.
3. Start the server. The console should say that CopperSorter 3.2.0 is enabled

The plugin creates a CopperSorter folder inside plugins with config.yml (defaults), 
settings.yml (changes you make in game), data.yml (your rooms, chests and routes), 
stats.yml, moves.log, history.log and a backups folder.

## Updating
Stop the server, replace the jar, start again. Your rooms and settings are kept. If the new 
version needs new defaults, the plugin saves your old config.yml as config.old.yml and 
writes a fresh one

## 3. Setting up your first sorting room

Step 1: mark the corners

Stand in one corner of your storage room and run /sorter setcorner1. Walk to the opposite 
corner and run /sorter setcorner2. The two corners define a box. The box also counts 20 
blocks above and below by default, so rooms with several floors work without extra setup. 
You can change that with /sorter set vertical-padding.

Step 2: check that the room is active

Run /sorter status. You should see your corners, the number of chests found, and how 
many golems are inside the room. If the chest count is 0, the chests are outside the box or 
in unloaded chunks

Step 3: add empty chests

Place several empty chests (or barrels) inside the room. Golems claim empty chests when 
they need a new place for a category, so leave enough free ones. A big room with many 
item types needs a lot.

Step 4: add golems

Build copper golems inside the room. Two to four is a good start. By default up to 4 golems 
work at the same time in each room, which you can change with /sorter set max-golems.
Step 5: add messy chests

Put mixed items in a few other chests. Within a few seconds a golem walks to a messy 
chest, takes a stack, holds it in its hand, walks to the right chest and drops it in.

Step 6: protect chests you want left alone

Look at a chest and run /sorter chest keep, or rename it with an anvil to [keep]. Golems 
never touch it.

Step 7: keep an existing layout (optional)

If you already sorted your chests by hand, run /sorter adopt before the golems start. 
Every non-empty chest becomes a category chest based on what is mostly inside it. 
Without this, golems treat filled chests as messy and sort them again.

Step 8: set a home spot (optional)

Stand where idle golems should wait and run /sorter sethome

## 4. How golems decide where an item goes

For every stack, a golem works through these steps in order:
1. Valuables go to the review chest: totems of undying, elytra, nether stars, beacons, 
dragon eggs, enchanted golden apples, hearts of the sea, netherite gear, shulker 
boxes and renamed items.

2. Your own rules: items you forced into a category with /sorter override, then your own 
categories.

3. Damaged gear: tools and armor with less than 40 percent durability left go to the 
damaged chest.

4. Enchanted items: enchanted books go to a books chest and enchanted gear to an 
enchanted chest.

5. Colored blocks: wool and carpet, concrete, terracotta, glass and dyes each get their 
own chest, with the colors in rainbow order inside.

6. The item name decides the rest: armor, weapons, tools, food, wood, redstone, ores, 
building blocks, and misc for everything else.

Then the sort mode decides what kind of chest is used

* smart (default): items on the dedicated list, like cobblestone, dirt, logs, diamonds and 
iron, get a chest of their own. Everything else goes into a category chest

* category: one chest per category.

* item: every item type gets its own chest.

Change it with /sorter set sort-mode smart, category or item.

### Which chest exactly

The golem uses the nearest chest of that category that still has room. It opens a new 
chest only when every existing one is really full. When no chest has room it claims an 
empty chest, and if there is none it falls back to the misc chest. With fill-strategy set to 
fullest, it fills the fullest chest first.

### Tidying

Inside each chest the plugin merges half-full stacks and puts items in order, colors in 
rainbow order. Golems also move items that sit in the wrong chest, combine half-full 
stacks across chests, collect items lying on the floor, empty shulker boxes and sort what 
is inside, and empty a duplicate category chest when another one has room for 
everything.


# will add more things later on this wiki
