# CAISSA Scan - Design Guidelines

## 1. Brand Identity

**Purpose**: CAISSA Scan empowers chess players to digitize, correct, and deeply analyze chess positions from any source. It's a precision tool for serious players.

**Aesthetic Direction**: **Strategic Precision** - Clean, focused, and confident. Think "professional chess software meets modern mobile design." High contrast for board clarity, deliberate use of space, and zero decoration that doesn't serve the game. The unique autoplay feature should feel like unlocking a secret superpower.

**Memorable Element**: The Engine vs Engine autoplay is the hero feature - visualized with a distinctive "⚡ AUTO PLAY" button with electric blue accent that stands out against the dark interface.

## 2. Navigation Architecture

**Root Navigation**: Tab Bar (4 tabs)
- **Scan** (camera icon) - Primary action
- **Library** (folder icon)
- **Analysis** (brain/chart icon)
- **Settings** (gear icon)

**Screen List**:
1. Scan/Import (Home) - Capture or import chess diagrams
2. Position Editor - Manual board setup with piece palette
3. Analysis - Engine analysis with autoplay mode
4. Library - Saved positions list
5. Settings - App preferences and account

## 3. Screen-by-Screen Specifications

### Scan/Import Screen
**Purpose**: Entry point for capturing chess positions

**Layout**:
- Header: Transparent, title "CAISSA Scan", right button "?" (help)
- Main content (non-scrollable):
  - Large camera preview (fills 60% of screen)
  - Bottom controls:
    - "Scan with Camera" (primary button)
    - "Import from Gallery" (secondary button)
  - Quick access: "Recent Positions" (3 thumbnails, horizontally scrollable)
- Safe area: Top = headerHeight + 24px, Bottom = tabBarHeight + 24px

**Components**: Camera preview, primary/secondary buttons, thumbnail cards

**Empty State**: If no recent positions, show chess knight illustration with "No positions yet"

### Position Editor Screen
**Purpose**: Review scanned image and manually place/correct pieces

**Layout**:
- Header: Default navigation, title "Edit Position", right button "✓" (Save)
- Main content (scrollable):
  - Imported image thumbnail (if applicable, collapsible)
  - Interactive chessboard (centered, square aspect ratio)
  - Piece palette (2 rows: white pieces, black pieces)
  - Controls section:
    - Side to move toggle (White/Black)
    - Castling rights (4 toggle chips: K Q k q)
    - Board flip button
    - Clear board button
  - Live FEN display (copyable text box)
  - Action buttons: "Analyze", "Share FEN", "Save to Library"
- Safe area: Top = 24px, Bottom = tabBarHeight + 24px

**Components**: Chessboard widget, piece palette grid, toggle switches, chip buttons, text input, action buttons

### Analysis Screen
**Purpose**: Deep position analysis and autoplay

**Layout**:
- Header: Default navigation, title "Analysis", right button "⚙" (engine settings)
- Main content (scrollable):
  - Chessboard (interactive if in play mode)
  - **HERO: "⚡ AUTO PLAY" button** (full width, electric blue, glowing effect)
  - Autoplay controls (when active):
    - Play/Pause/Stop buttons
    - Speed slider (0.2s - 2.0s per move)
  - Engine toggle: "Engine: ON/OFF"
  - Top 3 lines display (when engine ON):
    - Move notation + evaluation for each line
  - Move list (PGN format, scrollable)
  - Mode selector: "Analysis Only", "vs Engine", "Autoplay"
- Safe area: Top = 24px, Bottom = tabBarHeight + 24px

**Components**: Chessboard, prominent CTA button, control buttons, slider, evaluation cards, move list

**Empty State**: When no analysis run yet, show "Start engine or autoplay to analyze"

### Library Screen
**Purpose**: Browse and manage saved positions

**Layout**:
- Header: Default navigation, title "My Library", right button "+" (new position)
- Search bar (sticky below header)
- Main content (scrollable list):
  - Position cards (title, date, optional thumbnail, tags)
  - Each card tappable to open in editor/analysis
- Safe area: Top = 24px, Bottom = tabBarHeight + 24px

**Components**: Search bar, list cards with thumbnails

**Empty State**: Chess pieces illustration with "No saved positions. Tap + to create one."

### Settings Screen
**Purpose**: App configuration

**Layout**:
- Header: Default navigation, title "Settings"
- Main content (scrollable form):
  - Profile section (avatar, display name)
  - Preferences:
    - Board theme (dropdown)
    - Piece set (dropdown)
    - Default engine depth
    - Notifications toggle
  - About section (version, terms, privacy)
- Safe area: Top = 24px, Bottom = tabBarHeight + 24px

**Components**: Form inputs, dropdowns, toggles, section headers

## 4. Color Palette

**Primary**: Electric Blue (#00D4FF) - Used for autoplay button, active states, accents
**Background**: Deep Charcoal (#1A1D23)
**Surface**: Dark Slate (#252830)
**Surface Elevated**: #2E3239
**Text Primary**: Pure White (#FFFFFF)
**Text Secondary**: Cool Gray (#A0A4AB)
**Success**: Chess Green (#4CAF50)
**Error**: Warning Red (#FF5252)
**Board Light Squares**: Warm Beige (#F0D9B5)
**Board Dark Squares**: Rich Brown (#B58863)

## 5. Typography

**Font**: System fonts (SF Pro for iOS, Roboto for Android)
**Type Scale**:
- H1 (Screen Titles): 28px, Bold
- H2 (Section Headers): 20px, Semibold
- Body: 16px, Regular
- Caption (FEN, timestamps): 14px, Regular, mono-spaced for FEN
- Button Text: 16px, Semibold

## 6. Assets to Generate

**Required**:
- `icon.png` - CAISSA logo with stylized knight piece on electric blue background - App icon
- `splash-icon.png` - Same as icon.png - Splash screen
- `empty-library.png` - Minimalist chess pieces (king + queen silhouettes) - Library empty state
- `empty-recent.png` - Subtle chess board grid pattern - Scan screen when no recent positions
- `knight-helper.png` - Single chess knight illustration - Help/onboarding screens

**Recommended**:
- `avatar-default.png` - Chess piece-themed avatar (pawn silhouette) - Default profile picture
- `autoplay-hero.png` - Two facing engine/computer icons with lightning bolt - Analysis screen autoplay feature highlight

**Visual Style**: All assets should use dark backgrounds with electric blue accents, clean vector-style illustrations, chess-themed but modern (not classical/vintage).