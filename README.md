# Networked Jewel Defender Game

A simple networked multiplayer game built with raylib and C.

## Features

- **Menu System**: Start screen with Host and Join buttons
- **3D Game World**: Flat plane environment with grid
- **Player Movement**: Arrow keys or WASD to move around
- **Multiplayer Ready**: Framework for client/server networking
- **State Management**: Clean state machine for different game screens

## How to Play

### Server Mode (Headless)
1. **Start Server**: Run `./start.sh --server`
2. **Server Console**: Shows player connections and disconnections
3. **Stop Server**: Press Ctrl+C in the server terminal

### Client Mode (Graphics)
1. **Start Client**: Run `./start.sh` (normal mode)
2. **Choose Mode**: 
   - Click "Host Game" to start a local server + client
   - Click "Join Game" to connect to an existing server
3. **Move Around**: Use arrow keys or WASD to move your cube
4. **Return to Menu**: Press ESC to go back to the main menu

### Multiplayer Setup
1. **Option 1**: Run `./start.sh --server` in one terminal, then `./start.sh` in another
2. **Option 2**: Run `./start.sh` twice and click "Host" in one, "Join" in the other

## Building and Running

### Prerequisites
- raylib (install with `brew install raylib` on macOS)
- gcc or clang
- make

### Build Commands
```bash
# Build the game
make

# Clean and rebuild
make clean && make

# Run the game (client mode)
make run

# Run headless server
./start.sh --server

# Run client
./start.sh
```

## Project Structure

```
src/
├── main.c                 # Main entry point
├── game_context.c/h       # Global game state management
├── input_controls.c/h     # Input handling system
├── state_manager.c/h      # State machine management
├── game_states/           # Game state implementations
│   ├── menu_state.c/h     # Main menu with host/join buttons
│   ├── game_state.c/h     # 3D game world
│   └── loading_state.c/h  # Loading screen
├── network/               # Networking framework (placeholder)
│   ├── server.c           # Server implementation
│   ├── client.c           # Client implementation
│   └── network_common.c/h # Shared network structures
└── rendering/             # Rendering system (placeholder)
    └── renderer.c/h       # 3D rendering functions
```

## Current Status

✅ **Completed Features:**
- Basic game framework with raylib
- Menu system with host/join buttons
- 3D game world with flat plane
- Player movement with arrow keys/WASD
- State management system
- Build system with Makefile
- **ENet networking implementation**
- **Real-time multiplayer synchronization**
- **Authoritative server architecture**
- **Headless server mode**
- **Client-side interpolation for smooth movement**
- **60Hz network updates**

🚧 **In Development:**
- Additional game features
- Sound effects and music
- Better UI/UX

## Technical Details

- **Graphics**: raylib with OpenGL
- **Language**: C99
- **Build System**: Makefile
- **Target Platform**: Desktop (macOS, Linux, Windows)
- **Network Port**: 6000 (planned)

## Future Enhancements

- Real client/server networking
- Multiple player support
- Game objects and interactions
- Sound effects and music
- Better UI/UX
- Game persistence 