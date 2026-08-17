# arenaShooter_OLNEY

A third-person arena shooter built in Unreal Engine 5.8.

## About

arenaShooter_OLNEY is a third-person shooter where the player controls a female character (Quinn) in an open arena environment. The player can move, aim, and fire projectiles at targets using a grenade launcher-style weapon system.

## Features

- Third-person player character (Quinn — female mannequin)
- Grenade launcher projectile system
- Projectile movement with gravity
- Mouse-click to fire
- Open arena environment

## Built With

- Unreal Engine 5.8
- Blueprint Visual Scripting (no C++)
- Third Person template base
- First Person content pack (for character assets)
- macOS (MacBook Pro M4 Max)

## Controls

| Action | Key |
|--------|-----|
| Move | W A S D |
| Look / Aim | Mouse |
| Jump | Space |
| Fire Projectile | Left Mouse Button |

## Project Structure

```
arenaShooter_OLNEY/
├── Content/
│   ├── Blueprints/           # Game logic and character blueprints
│   │   ├── BP_ThirdPersonCharacter  # Player character with shooting
│   │   └── BP_Projectile            # Grenade launcher projectile
│   ├── Characters/           # Quinn and mannequin assets
│   └── Maps/                 # Arena level(s)
├── Config/                   # Project settings
└── arenaShooter_OLNEY.uproject
```

## Author

**JoAnn Olney**

Southern New Hampshire University

Mathematics & computer science 

## Course

GAM-207 — Game Development
SNHU 
