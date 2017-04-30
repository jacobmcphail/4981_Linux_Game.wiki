```
.
└── 4981_Linux_Game
    ├── assets
    │   ├── fonts
    │   │   ├── kenpixelsquare.ttf
    │   │   ├── Overdrive\ Sunset.otf
    │   │   ├── SEGOEUIL.ttf
    │   │   ├── SEGOEUISL.ttf
    │   │   └── SEGUISB.ttf
    │   ├── FSMStyleGuide.png
    │   ├── PseudoCodeStyleGuide.png
    │   ├── sounds
    │   │   ├── Dark\ Nebula.ogg
    │   │   ├── Drop\ 1.ogg
    │   │   ├── Drop\ 2.ogg
    │   │   ├── Laser\ Pistol\ 1.ogg
    │   │   ├── Laser\ Rifle\ 1.ogg
    │   │   ├── Pick\ Up\ 1.ogg
    │   │   ├── Pick\ Up\ 2.ogg
    │   │   ├── Reload\ 1.ogg
    │   │   ├── ~testsound_death1.ogg
    │   │   ├── ~testsound_menuv01.ogg
    │   │   ├── ~testsound_playergrunt1.ogg
    │   │   ├── ~testsound_zombiegrunt1.ogg
    │   │   ├── Turret\ 1.ogg
    │   │   └── Zombie\ Groan\ 1.ogg
    │   ├── texture
    │   │   ├── arrow.png
    │   │   ├── babyz1.png
    │   │   ├── barricade.png
    │   │   ├── base.png
    │   │   ├── checkerboard.png
    │   │   ├── guns.20.png
    │   │   ├── HandGun.png
    │   │   ├── Map
    │   │   │   ├── dirt_grass.png
    │   │   │   ├── mars_dirt.png
    │   │   │   └── middle_dirt.png
    │   │   ├── mohawk_sprite_sheet_0.25.png
    │   │   ├── replace_me.png
    │   │   ├── Rifle.png
    │   │   ├── shotGun.png
    │   │   ├── SpriteSheets
    │   │   │   ├── babyz.png
    │   │   │   ├── digger.png
    │   │   │   ├── laser.png
    │   │   │   ├── mapObjects.png
    │   │   │   ├── mohawk.png
    │   │   │   ├── weapons.png
    │   │   │   └── zombieboss.png
    │   │   ├── textbox.png
    │   │   ├── turret.png
    │   │   ├── wall.png
    │   │   ├── zombie_.png
    │   │   └── zombie.png
    │   └── TitleScreen_Marz.png
    ├── include
    │   └── SpriteManager.h
    ├── makefile
    ├── README.md
    └── src
        ├── audio
        │   ├── AudioManager.cpp
        │   └── AudioManager.h
        ├── basic
        │   ├── Entity.cpp
        │   ├── Entity.h
        │   ├── LTimer.cpp
        │   ├── LTimer.h
        │   ├── Movable.cpp
        │   └── Movable.h
        ├── buildings
        │   ├── Barricade.cpp
        │   ├── Barricade.h
        │   ├── Base.cpp
        │   ├── Base.h
        │   ├── Object.cpp
        │   ├── Object.h
        │   ├── Wall.cpp
        │   └── Wall.h
        ├── collision
        │   ├── CollisionHandler.cpp
        │   ├── CollisionHandler.h
        │   ├── HitBox.cpp
        │   ├── HitBox.h
        │   ├── Quadtree.cpp
        │   └── Quadtree.h
        ├── creeps
        │   ├── Zombie.cpp
        │   └── Zombie.h
        ├── game
        │   ├── Game.cpp
        │   ├── Game.h
        │   ├── GameManager.cpp
        │   ├── GameManager.h
        │   ├── GameState.h
        │   ├── GameStateMatch.cpp
        │   ├── GameStateMatch.h
        │   ├── GameStateMenu.cpp
        │   ├── GameStateMenu.h
        │   └── Level.h
        ├── inventory
        │   ├── BasicMedkit.cpp
        │   ├── BasicMedkit.h
        │   ├── Consumable.cpp
        │   ├── Consumable.h
        │   ├── Inventory.cpp
        │   ├── Inventory.h
        │   ├── WeaponDrop.cpp
        │   ├── WeaponDrop.h
        │   └── weapons
        │       ├── HandGun.cpp
        │       ├── HandGun.h
        │       ├── InstantWeapon.cpp
        │       ├── InstantWeapon.h
        │       ├── Rifle.cpp
        │       ├── Rifle.h
        │       ├── ShotGun.cpp
        │       ├── ShotGun.h
        │       ├── Weapon.cpp
        │       └── Weapon.h
        ├── log
        │   ├── log.cpp
        │   └── log.h
        ├── main.cpp
        ├── player
        │   ├── Marine.cpp
        │   ├── Marine.h
        │   ├── Player.cpp
        │   └── Player.h
        ├── sprites
        │   ├── Renderer.cpp
        │   ├── Renderer.h
        │   └── SpriteTypes.h
        ├── turrets
        │   ├── Turret.cpp
        │   └── Turret.h
        └── view
            ├── Camera.cpp
            ├── Camera.h
            ├── Window.cpp
            └── Window.h
```