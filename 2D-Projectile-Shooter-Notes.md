# MVP
- Networking 2v2, client auto connects to existing game
- Movement 
- Health
- Basic HUD: show health, show wind speed
- Turn based
- One existing map / terrain
- terrain should be destructible
- Basic projectile weapon
- Wind

# Basic Gameplay
- Turn based online multiplayer game
- Each player controls one unit
- On each player's turn, the objective is to position their character such that they are able to find an angle and power that will allow them to shoot a projectile and hit an enemy, dealing damage.
- Movement is limited by an available range each turn, as well as the inability to climb slopes that are too steep.
- Angle is limited to a certain range based on the slope the player is currently standing on.


# Terrain/Maps
- Maps should (in my opinion) be hand crafted and not procedurally generated.
- Terrain is destructible and missed shots can create craters that enemies/allies will have to deal with.
- Players that fall through the bottom of the map (by walking off a ledge or getting shot) are instantly killed.
- Each map has certain weather patterns which will affect the way the players play their turn
    - **Wind** - Angle and force that affects the way projectiles fly through the air, constantly changes.
    - **Energy Beam** - Powers up projectiles when they fly through them.
    - **Tornado** - Alters a projectile's trajectory by changing their angle/force when they pass through.
    - **Portals** - Teleports a projectile from one location to another (maintaining momentum).
    - _Ideas for more weather patterns?_

# Characters / Classes
- Players can choose from a variety of characters/classes with different play styles
    - Each class has three weapon modes
        - **Primary** -  Basic projectile that inflicts a minimal amount of damage
        - **Secondary** - Class specific projectile that is moderately difficult to aim but has the potential to inflict more damage
        - **Special** - Class specific projectile that is highly difficult to aim but has the potential to inflict large amounts of damage
            - Goes on cooldown when used (3-5 turns)
    - Each class' weapons should vary significantly, and no two classes should play the same.
# Ideas for classes and class based weapons
- **Rocket Launcher**
    - __Primary__ - Fires a single rocket that flies in a predictable arc, low damage, low area of effect.
    - __Secondary__ - Fires two rockets that intertwine each other back and forth for a set amount of time before coming together, players will have to fire the shot with a high enough angle such that the rockets have enough time to merge before hitting an enemy, or risk hitting half or none of the shot.
    - Example of the arc from Gunbound
        ![pretend they're rockets, not turtle jizz, heh.](http://i.imgur.com/0XyxDUQ.jpg)
    - __Special__ - fires a cluster bomb that releases many tiny explosions around a large area on impact, more shots are released the longer the bomb was in the air.
# Items / Loadout
- In addition to class, players can choose a loadout of items or powerups that they can use during their turn.
- The player only has a limited inventory space to carry these items
- Some items take up more room than others
- Each item is a one-time use
    - **Double Shot** - Fires two shots in quick succession, skips the player's next turn.
    - **Explosive shot** - Attaches an explosive to the player's shot that increases its blast radius.
    - **Leech shot** - Allows a player to heal for a percentage of the damage dealt this turn.
    - **Teleport** - Turns the player's shot into a tracer that teleports the player to its location as soon as it lands.
    - **Wind change** - Randomizes the angle and force of the wind as soon as the player's turn is over, this change is permanent.
    - **Medkit** - Restores a portion of the player's health, the player's turn is over as soon as this item is used (i.e. the player cannot shoot).
    - **Shield** - Provides invulnerability for one instance of damage.
    - **Sticky Feet / Tank Track** - Doubles movement range for this turn, allows climbing over steep hills.
    - **Defensive Gas** - Fires a shot that explodes on a timer, creating a cloud of gas that will slow down projectiles that pass through it until the player's next turn.
    - _Ideas for more items?_

# Game Modes
- Multiplayer Deathmatch
    - **Team Deathmatch** - Each team is given a set amount of respawns
    - **Free For All** - No respawn, last man standing
- Practice Range
    - Single player mode with targets for the player to practice aiming
- Challenge Mode
    - Similar to practice range, but the player is scored based on how many consecutive  targets they can hit before missing a shot, includes leaderboards.
- _Ideas for more objective based multiplayer modes?_