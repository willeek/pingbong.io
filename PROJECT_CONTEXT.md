# pingbong.io - Project Context

## Overview
Single-file HTML5 canvas game (`index.html`) - a two-player penalty shootout / pong-style game with green-on-black retro styling.

## Game Structure
- **Ball**: Bounces between two goalkeepers; scores when passing left/right edge
- **goalkeeper1** (left): x=20, controlled by player 1
- **goalkeeper2** (right): x=canvas.width-40, controlled by player 2
- Particle effects on collisions; Web Audio score sound

## Controls (updated 2026-09-01)
| Player | Side | Keyboard | Touch |
|--------|------|----------|-------|
| Player 1 | Left | **W** (up), **S** (down) | Tap upper/lower half of left side |
| Player 2 | Right | **Arrow Up**, **Arrow Down** | Tap upper/lower half of right side |
| Start local game | - | **Enter** or menu button | Menu button |

## Online multiplayer (added 2026-12-18)
- Menu: "Local 2 players", "Create online game" (shows a 5-letter code + invite link `?join=CODE`), or type a code and Join.
- Peer-to-peer over WebRTC using PeerJS (loaded from unpkg) and the free public PeerJS signalling server, so no backend is needed and any static host works.
- Host plays the left keeper and runs the ball/score; guest plays the right keeper and sends only its up/down input. Host sends state every frame.
- Online, each player uses W/S or arrow keys or touch anywhere for their own keeper.
- If no message arrives for 4s (or the connection closes) both sides return to the menu.
- Testing tip: `?peerhost=127.0.0.1:9000` points at a local PeerJS server (`npm i peer`).

Previously left used Arrow Left/Right; changed to W/S for two-player keyboard play without key conflicts.

## Tech
- Pure HTML/CSS/JS, no build step or npm
- Canvas: 760x500, responsive wrapper max 760x500
- Hosting: static; no build step

## Recent Changes
- 2026-12-18: Online multiplayer (PeerJS/WebRTC), start menu overlay; removed stray xlsx-loader script that sat before <!DOCTYPE>
- 2026-09-01: Keyboard controls split - left W/S, right arrow up/down
