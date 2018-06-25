# Player
![Player](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/player.png?raw=true)

Main game character.

* Lives: 3
* Attack: Yes, player input
* Move: Yes, player input
* Collision: with all objects besides [Player's bullet](#players-bullet)
* Features: when taking damage create wave, which destroy [enemy's bullets](#enemys-bullets) and push out [enemies](#enemies)

# Bullets
### Player's bullet
![Player](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/player_bullet.png?raw=true)

* Collision: with all objects besides self and [Enemy's bullet [Type 2]](#enemys-bullet-type-2)
* Features: inflict damage upon [enemies](#enemies)
* Use: [Player](#player)

## Enemy's bullets
### Enemy's bullet [Type 1]
![Bullet](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/enemy_bullet_type_1.png?raw=true)

* Collision: with all objects besides self, all [enemy's bullets](#enemys-bullets) and [all enemies](#enemies)
* Features: inflict damage upon [player](#player)
* Use: [all enemies](#enemies)

### Enemy's bullet [Type 2]
![Bullet](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/enemy_bullet_type_2.png?raw=true)

* Collision: with all objects besides self, [Player's bullet](#players-bullet), all [enemy's bullets](#enemys-bullets) and [all enemies](#enemies)
* Features: inflict damage upon [player](#player)
* Use: [all enemies](#enemies) besides [Enemy [Type 1]](#enemy-type-1) and [Enemy [Type 2]](#enemy-type-2)

### Enemy's bullet [Type 3]
![Bullet](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/enemy_bullet_type_3.png?raw=true)

* Collision: with all objects besides self, all [enemy's bullets](#enemys-bullets) and [all enemies](#enemies)
* Features: inflict damage upon [player](#player)
* Use: [Enemy [Type 3]](#enemy-type-3)

# Enemies
### Core
![Core](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/core.png?raw=true)

* Lives: 8
* Attack: Yes, AI
* Move: Yes, AI
* Collision: with all objects besides [enemy's bullets](#enemys-bullets)
* Features: when destroyed then game the end

### Core Shield
![Core Shield](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/core_shield.png?raw=true)

* Lives: invulnerable
* Attack: No
* Move: Yes, with [core](#core)
* Collision: with all objects besides [enemy's bullets](#enemys-bullets)
* Features: self destroy when [all enemies](#enemies) besides the [core](#core) are destroyed 
* Use: [Core](#core)

### Enemy [Type 1]
![Enemy Type 1](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/enemy_type_1.png?raw=true)

* Lives: 1
* Attack: Yes, AI
* Move: Yes, AI

### Enemy [Type 2]
![Enemy Type 2](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/enemy_type_2.png?raw=true)

* Lives: 1
* Attack: Yes, AI
* Move: Yes, AI
* Features: has a shield which block [Player's bullet](#players-bullet)

### Enemy [Type 3]
![Enemy Type 3](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/enemy_type_3.png?raw=true)

* Lives: 5
* Attack: Yes, AI
* Move: No/(Yes, AI)

### Enemy [Type 4]
![Enemy Type 4](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/enemy_type_4.png?raw=true)

* Lives: 5
* Attack: Yes, AI
* Move: No/(Yes, AI)
* Features: has a shields which block [Player's bullet](#players-bullet)

# Bombs
### Bomb [Type 1]
![Bomb](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/enemy_bomb_type_1.png?raw=true)

* Lives: 1
* Attack: No
* Move: No
* Features: when destroying create wave, which destroy [enemies](#enemies) and [enemy's bullets](#enemys-bullets)

### Bomb [Type 2]
![Bomb](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/enemy_bomb_type_2.png?raw=true)

* Lives: 1
* Attack: No
* Move: Yes, AI
* Features: when destroying create wave, which destroy [enemies](#enemies) and [enemy's bullets](#enemys-bullets)

# Obstacles
### Obstacle [Type 1]
![Obstacle](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/obstacle_type_1.png?raw=true)

* Lives: invulnerable
* Attack: No
* Move: No
* Collision: with all objects

### Obstacle [Type 2]
![Obstacle](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/obstacle_type_2.png?raw=true)

* Lives: 2
* Attack: No
* Move: No
* Collision: with all objects
* Features: can destroy by [player](#player)

### Obstacle [Type 3]
![Obstacle](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/obstacle_type_3.png?raw=true)

* Lives: 2
* Attack: No
* Move: No
* Collision: with all objects
* Features: can destroy by [player](#player)

### Obstacle [Type 4]
![Obstacle](https://github.com/machinecore/nier-arcade/blob/dev/Wiki/Images/obstacle_type_4.png?raw=true)

* Lives: invulnerable
* Attack: No
* Move: No
* Collision: with all objects
* Features: when a [player](#player) touches, he is dealt damage