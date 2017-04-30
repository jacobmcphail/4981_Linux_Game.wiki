Entity Hierarchy

# Main Parent
## Entity

* All rendered objects in the game are Entities.

* The Entity Class contains and controls the coordinates of all its child classes along the hitboxes for its child classes

* The Entity class also saves an int32_t as its id. This can be used to look up the entity in its respective manager.

* Entities also have 2 SDL_Rect`s destRect is the Rect that is actually rendered in the game’s world all the hitboxes and the player’s coordinates are based on this rect. The other Rect is the srcRect this is the Rect is on the sprite sheet and specifies which sprite image to currently render on the destRect

* Entities have 4 hitboxes movement, projectile, damage, and pickup. Just because the Entity has this does not mean it uses them. THe hitboxes coordinates are based on the the destRect, their sizes can be specified by the constructor used, or set to equal the destRect size.


# Second Level
## Drop: Inherits From Entity
* Drops are Entities that contain items (Weapons, consumables, barricades) that the player can “Pick up”

* Drops have a Pickup hitbox that when a player’s marine’s movement hitbox overlaps with allows the player to pick up the item that the drop contains

* When a drop’s item is picked up it stops being rendered

## Movable: Inherits From Entity
* Movables are Entities whose Coordinates, angles or both change while they are rendering.

* Movable is a virtual class that contains all the functions that have to do with the Entity`s movement, velocity and angle.

## Object: Inherits From Entity
* Objects are static entities that and rendered in one location and only interact based on their hitboxes


# Third Level
## WeaponDrop: Inherits From Drop
* WeaponDrop Entities contain the id of the Weapon that they are “Holding”. This Id can be used to find the Weapon in the weaponManager used by the GameManager Class

* When a WeaponDrop is picked up the marine that picked it up gets the Weapon that the WeaponDrop was “Holding” placed into their inventory. If this is successful the WeaponDrop stops being rendered

* WeaponDrops are created when a player purchases and Weapon from the store or when a player drops the weapon they are currently holding

* WeaponDrops Purchased from the store will appear in the DropZone area on a drop point. A WeaponDrop cannot appear on a drop point that is already occupied by any other Drop and will only be able to appear there when the other Drop is picked up.

## ConsumeDrop: Inherits From Drop
* ConsumeDrop Entities contain the id of the Consumable that they are “Holding”. This Id can be used to find the Consumable in the Consumable Manager used by the GameManager Class

* When a ConsumeDrop is picked up the marine that picked it up gets the Consumable that the ConsumeDrop was “Holding” placed into their inventory. If this is successful the ConsumeDrop stops being rendered

* ConsumeDrops are created when a player purchases and Consumable from the store.

* ConsumeDrop Purchased from the store will appear in the DropZone area on a DropPoint. A ConsumeDrop cannot appear on a drop point that is already occupied by any other Drop and will only be able to appear there when the other Drop is picked up.

## AmmoDrop: Inherits From Drop
* AmmoDrop Entities contain the id of the Consumable that they are “Holding”. This Id can be used to find the Consumable in the Consumable Manager used by the GameManager Class

* When a AmmoDrop is picked up the ammo amount for the current selected gun of the marine that picked it up gets set the the max amount.

* AmmoDrops are created when a player purchases Ammo from the store.

* AmmoDrop Purchased from the store will appear in the DropZone area on a DropPoint. A AmmoDrop cannot appear on a drop point that is already occupied by any other Drop and will only be able to appear there when the other Drop is picked up.

## Marine: Inherits From Movable
* Marines Are Entities controlled by the players

* Each one has its own health and state

* Health is used to keep track if the Marine is alive 

* State is used for sprite rendering

* The Marine also has an Inventory

* In the Inventory is the Marines Weapons and Consumables

## Zombie: Inherits From Movable
* Zombies are controlled by the AI and are the Enemies in the game

* Each one has its own health and state

* Health is used to keep track if the Zombie is alive 

* State is used for sprite rendering 

## Turret: Inherits From Movable
* Turrets are Entities that are controlled by the AI

* Turrets don't move but the angle in which they face changes

* Each has its own health that when depleted causes the turret to be destroyed and to stop rendering 

* They shoot at Zombies and can be picked up and placed by Marines (Players) 

## Wall: Inherits From Object
* Walls Are Entities that other Entities cannot moved through, destroy, or shoot through

* These will be used to map out the paths and areas of the world

## Barricade: Inherits From Object
* Barricades like Walls cannot be moved through by other Entities however Zombies can destroy them and Marines can shoot over them

* Barricades can be placed by Marines to temporarily obstruct the paths of Zombies

## Base: Inherits From Object
* There is only one Base Entity in the game this is what the Players protects and the Zombies try to destroy.

* The Base Entity acts like the Wall Entity in the way that other Entities cannot move through it and marines can't shoot over it. However Zombies can destroy it

* The base is where the marines spawn after dying. After spawning a Marine the bases health decrements
Once the Bases health reaches 0 the Players lose the game

* The bases health also decrements when a Zombie attacks it

## Store: Inherits From Object
* Store Entities Cannot be destroyed nor can they be moved through.

* A Player However can got to a store and purchase Items (Weapons, Turrets, Barricades, Consumables, Ammo)

* After a player purchases an Item the store will spawn the items corresponding Drop (which contains said item) in the DropZone on a vacant DropPoint 

* Before a transaction finishes they Store first checks the DropZone for a vacant DropPoint if a Vacancy does not exist it will notify the Player that the transaction cannot be complete because the DropZone is full

# Level 4
## WeaponStore: Inherits From Store
* The WeaponStore sells weapons and Ammo to the Player and spawns WeaponDrops and Ammo Drops in the DropZone

* When a Player’s Marine interacts with a WeaponStore and UI menu will appear showing the selection of weapons and ammo that they may buy

## ItemStore: Inherits From Store
* The Itemstore Sells Barricades and Turrets to the Player and spawns them in the DropZone for the player to pick up and use. 

* When a Player’s Marine interacts with a ItemStore and UI menu will appear giving them a choice to buy either a Turret or Barricade

## ConsumableStore: Inherits From Store
* The ConsumableStore sells weapons and Ammo to the Player and spawns ConsumeDrops and Ammo Drops in the DropZone
When a Player’s Marine interacts with a ConsumeStore and UI menu will appear showing the selection of Consumables that they may buy
