# CAISSA Scan - Chess Position Scanner & Analyzer

## Overview
CAISSA Scan is a cross-platform mobile app that allows users to scan/import chess diagrams, generate and edit FEN positions, and analyze/play positions with a built-in chess engine. The unique feature is "Engine vs Engine Autoplay" - one-tap to watch the engine play against itself.

## Architecture: FEN as Single Source of Truth
**IMPORTANT**: The chessboard state ALWAYS comes from FEN string. Images are ONLY references/thumbnails.

### Core Principles:
- `currentFEN` (string) is the single source of truth for all board state
- All screens (Setup, Analysis, Autoplay) load the board from FEN via `loadPositionFromFEN()`
- Images are NEVER overlaid on the board - they are shown as separate reference thumbnails
- Engine analysis and autoplay operate purely on FEN/gameState

## Image Scanning Flow (Manual Setup MVP)
**IMPORTANT**: This is MANUAL piece placement, NOT automatic recognition. ML-based detection is planned for Phase 2.

1. **Board Crop Screen**: User uploads image, drags 4 corner handles to match chessboard edges, can rotate 90° and flip H/V
2. **Manual Setup Screen**: 
   - Shows clean chessboard rendered from FEN (no image overlay)
   - Reference image shown as small thumbnail - tap to view full-screen with pinch-to-zoom
   - User selects a piece from palette, then taps squares to place it (fast placement mode)
   - Visual indicators show when both kings are placed (required)
   - Live FEN updates as pieces are placed
3. **Validation**: Must have exactly 1 white king and 1 black king to proceed
4. **Analysis Screen**: Load and analyze position from FEN only (no images in pipeline)

## Tech Stack
- **Frontend**: React Native with Expo (Expo Go compatible)
- **Backend**: Express.js server for API and static file serving
- **Storage**: AsyncStorage for local persistence (offline-first)
- **Chess Logic**: chess.js library for move validation and FEN parsing
- **Engine**: Custom JavaScript chess engine with:
  - Alpha-beta pruning with quiescence search
  - Piece-square tables for positional evaluation (including endgame king tables)
  - Move ordering (MVV-LVA style) for improved search efficiency
  - Extended opening book (26+ positions) for strong opening play

## Project Structure
```
client/
├── App.tsx                 # Root app component with ErrorBoundary
├── components/
│   ├── AutoPlayButton.tsx  # Animated autoplay control with glow effect
│   ├── Chessboard.tsx      # Interactive responsive chess board with SVG pieces
│   ├── ChessPiece.tsx      # SVG piece components (Classic Staunton & Minimal themes)
│   ├── EngineLines.tsx     # Engine analysis display (multi-PV)
│   ├── EvalBar.tsx         # Animated evaluation bar
│   ├── FenDisplay.tsx      # FEN with copy button
│   ├── MoveList.tsx        # PGN move list
│   ├── PiecePalette.tsx    # Piece selection for editor with SVG pieces
│   ├── PositionCard.tsx    # Library position cards
│   ├── SpeedSlider.tsx     # Autoplay speed control
│   └── ...
├── lib/
│   ├── chess-utils.ts      # FEN utilities, board manipulation
│   ├── engine.ts           # Chess engine with evaluation & search
│   └── storage.ts          # AsyncStorage persistence
├── navigation/
│   ├── RootStackNavigator.tsx
│   ├── MainTabNavigator.tsx
│   └── ...
└── screens/
    ├── ScanScreen.tsx          # Home with camera/gallery import
    ├── PositionEditorScreen.tsx # Manual position editor with Paste FEN
    ├── AnalysisScreen.tsx      # Engine analysis + autoplay
    ├── LibraryScreen.tsx       # Saved positions
    └── SettingsScreen.tsx      # Engine strength, piece theme

server/
├── index.ts               # Express server entry
└── templates/
    └── landing-page.html  # Web landing page
```

## Key Features

### 1. Position Editor
- Interactive chessboard with tap-to-place pieces
- High-quality SVG piece palette (Classic Staunton and Minimal themes)
- **Paste FEN** button for importing positions without reset
- Side to move toggle (White/Black)
- Castling rights (K/Q/k/q toggles)
- Board flip/rotate
- Clear/Reset board
- Live FEN display with copy button
- Save to library with title
- Open in Lichess analysis

### 2. Engine Analysis
- Built-in JavaScript chess engine (strong play, not Stockfish-level)
- Configurable depth (4-7, affects strength and speed)
- Multi-PV display (top 3 lines)
- Best move highlighting
- Evaluation bar with animated updates
- Extended opening book for strong opening play

### 3. Engine vs Engine Autoplay (Unique Feature)
- One-tap "AUTO PLAY" button with electric blue glow
- Immediate start - no dialogs needed
- Start/Pause/Resume controls
- Speed slider (0.5s - 3s per move)
- Live move list (PGN format)
- Last move highlighting
- Animated evaluation bar
- Auto-stop on checkmate/stalemate

### 4. Library
- Save positions with titles and tags
- Search/filter positions
- Delete positions
- Open in editor or analysis

### 5. Settings
- Engine depth (strength) slider: 4 (Fast) to 7 (Maximum)
- Autoplay speed slider: 0.5s to 3s
- Piece theme selection (Classic Staunton/Minimal)
- Board orientation preference

## Engine Technical Details

### Evaluation
- Material counting (P=100, N=320, B=330, R=500, Q=900)
- Piece-square tables for positional bonuses
- Endgame king tables for proper king activation
- Mobility bonus (legal moves count)
- Check penalty
- Castling rights bonus
- King safety considerations

### Search
- Alpha-beta pruning with proper cutoffs
- Quiescence search (captures/checks at leaf nodes, depth 6)
- Move ordering (MVV-LVA style):
  - Captures prioritized by victim value
  - Checks prioritized
  - Promotions prioritized
  - Castling bonus
  - Center control bonus
- Opening book integration with weighted random selection

### Opening Book (26+ positions)
Popular opening moves included:
- 1.e4, 1.d4, 1.Nf3, 1.c4
- Sicilian (all major variations)
- French Defense
- Scandinavian Defense
- Caro-Kann Defense
- Italian Game, Ruy Lopez
- Queen's Gambit
- Indian defenses (Nf6 systems)
- King's Indian Attack setups

## Running the App

### Development
```bash
npm run server:dev    # Start Express backend (port 5000)
npm run expo:dev      # Start Expo dev server (port 8081)
```

### Testing
- Scan QR code with Expo Go app (iOS/Android)
- Web preview at http://localhost:8081

## Environment Variables
- `EXPO_PUBLIC_DOMAIN` - Auto-set by Replit for API routing

## Recent Changes (v1.4.0)
1. **FEN as single source of truth**: Board state always from FEN, never from image overlay
2. **Reference image as thumbnail**: Tap to open full-screen viewer with pinch-to-zoom
3. **Clean board rendering**: No blurry image overlays - crisp SVG pieces on clean squares
4. **loadPositionFromFEN utility**: Central function for loading positions consistently
5. **Non-blocking autoplay**: Async loop with UI yielding - never freezes
6. **Pause/Resume/Stop controls**: Full autoplay control with visual feedback
7. **Engine strength improvements**: Depth 4-7 (min 4), expanded opening book
8. **SVG piece sets**: High-quality Classic Staunton and Minimal themes
9. **Helper tools**: "Add Kings" button for quick setup, enhanced live FEN display with validation status
10. **Scanner interface prepared**: `scanImage()` interface ready for future ML integration

## Architecture Decisions (FINAL)
**This architecture is locked and should not be changed:**
- Image = reference only (thumbnail + full-screen viewer)
- Chessboard state = ALWAYS generated from FEN
- Manual setup produces the FEN
- Analysis/Autoplay/Engine vs Engine operate ONLY from FEN
- NO image overlays on the board ever
- Future scanner must: call `scanImage()` → return `{suggestedFEN}` → navigate to ManualSetupScreen for confirmation

## Known Limitations
1. Image scanning uses manual crop/placement (ML integration planned for Phase 2)
2. Engine runs in JavaScript - strong but not Stockfish-level
3. No cloud sync - positions stored locally only
4. Camera/gallery requires device permissions

## Phase 2 Roadmap
- ML-based image-to-FEN scanning
- Perspective correction for photos
- Confidence overlay for detected squares
- Cloud sync for positions
- More piece themes
