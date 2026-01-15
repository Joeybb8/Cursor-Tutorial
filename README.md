# Kaboom.js Platformer Game

A simple browser-based platformer game built with Kaboom.js featuring square-shaped characters and platforms.

## 🎮 Game Description

This is a lightweight 2D platformer where you control a blue square character jumping across red platforms. The game uses simple geometric shapes instead of sprites, making it perfect for learning game development basics.

## 🚀 How to Run

1. Open `game.html` in any modern web browser
2. That's it! The game loads instantly - no build process or installation required

## 🎯 How to Play

### Controls

- **Move Left**: `Left Arrow` or `A`
- **Move Right**: `Right Arrow` or `D`
- **Jump**: `Space`, `W`, or `Up Arrow` (press twice for double jump!)

### Objective

Navigate your blue square character across the floating red platforms. Try to reach the highest platforms without falling off the screen!

### Game Mechanics

- **Gravity**: Your character is affected by realistic gravity
- **Double Jump**: You can jump up to 2 times before needing to land on a platform
- **Boundary Protection**: The player cannot move outside the left/right screen edges
- **Respawn**: If you fall off the bottom, you'll respawn at the starting position

## 🎨 Visual Design

- **Player**: Blue square (32x32 pixels)
- **Platforms**: Red rectangles of varying sizes
- **Ground**: Green platform at the bottom
- **Background**: Sky blue for a pleasant atmosphere

## 🛠️ Technology Stack

- **Kaboom.js v3000.0.1**: A JavaScript game library for making games fast and fun
- **HTML5**: Standard web markup
- **Vanilla JavaScript**: No additional frameworks required

## 📋 Features

- ✅ Smooth character movement
- ✅ Physics-based jumping and gravity
- ✅ Double jump ability
- ✅ Multiple platform levels
- ✅ Collision detection
- ✅ On-screen control instructions
- ✅ Responsive to keyboard input
- ✅ Automatic player respawn

## 🔧 Customization

Want to modify the game? Here are some easy tweaks you can make in `game.html`:

- **Movement Speed**: Change `MOVE_SPEED` (default: 300)
- **Jump Height**: Adjust `JUMP_FORCE` (default: 600)
- **Number of Jumps**: Modify `MAX_JUMPS` (default: 2 for double jump)
- **Gravity**: Modify `setGravity()` value (default: 1600)
- **Colors**: Update the `color()` values for player and platforms
- **Platform Layout**: Add or modify entries in the `platforms` array

## 📄 License

This project is open source and free to use for learning and experimentation.

## 🤝 Contributing

Feel free to fork this project and add your own features! Some ideas:
- Add collectible items
- Create moving platforms
- Implement a scoring system
- Add enemy obstacles
- Create multiple levels

---

**Enjoy the game!** 🎮✨
