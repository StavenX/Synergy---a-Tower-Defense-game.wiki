## Tower defense - quick summary  
In a tower defense game, enemies will spawn in one location and will move towards some end goal. They spawn in waves, and it is up to the user to prevent the enemies from reaching their goal. When an enemy reaches their goal, the user loses some amount of health. Repeatedly losing health leads to the player losing the game. Stopping enemies is done by placing towers along the enemies' path, which will then try to kill all the enemies in the tower's range. There is usually different types of towers, and the player's limit on how many towers they can place is the amount of gold they have available. Successfully clearing waves in a tower defense game requires good gold management, as well as having good strategies on tower placements.

# Current mechanics

### Placing towers  
A tower must be selected from the sidebar on the right. Assuming one has enough gold, one can then click on any of the valid tower spots on the map.  
<img src="https://github.com/StavenX/Synergy---a-Tower-Defense-game/blob/master/img/place-tower.gif" alt="Example of placing a tower" height="256px">


### Upgrading towers  
Some towers have the option to be upgraded. This can be done by simply clicking on the tower one wish to upgrade, assuming you have enough gold. An upgraded tower will have some of their stats boosted, such as attack speed, attack damage or attack range, in addition to having a different visual.  
<img src="https://github.com/StavenX/Synergy---a-Tower-Defense-game/blob/master/img/upgrade-tower.gif" alt="Example of upgrading towers" height="256px">


### The waves
Each wave has a set amount of enemies it will spawn, but the type of enemies that spawn are however somewhat random. The next wave will not begin until the player clicks a "next wave" button.


### Enemy behavior
The enemies move at a constant speed towards their end goal. If an enemy reaches its end goal, the player loses some amount of health, before the enemy is removed from the game (essentially instant killed).

### Tower behavior  
The towers have an attack range, and can only fire towards enemies inside of their range. If an enemy has left the tower's attack range after a shot has been fired, the enemy will still be hit. When a tower has found a valid target, it will not switch targets until the enemy either dies or leaves the tower's attack range. Towers prioritize the enemies who has the current shortest path to their end goal.


# Future mechanics / goals

### Tower placement
At some point in the future, towers will have a drag and drop feature from the shop onto the map. They can also be moved between the different valid spots between waves, potentially with a small fee.

### Tower types  
Some towers are "support towers" - they can not directly attack an enemy, but they support other towers. There can be different types of support towers. Some will boost towers in a radius around it, while some will boost only one tower. Boosts can be, but not limited to, higher attack speed, higher damage and longer range.

### Consumables  
Inexpensive items that can be placed on the enemies' path - effects can include dealing small amount of Area of Effect damage or slowing down enemies.

### Different maps
There will be a selection of maps to choose from. Their physical layout will be different, leading to somewhat different strategies being viable. Some maps will also have a different collection of enemies.
