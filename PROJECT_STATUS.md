# Oh Hell Scorecard - Project Status

## Project Overview
A single-page HTML/JavaScript scorecard application for the card game "Oh Hell", optimized for iPad/Apple Pencil use. The application is fully self-contained with no external dependencies or backend database.

**Repository:** https://github.com/mliberty1/oh_hell
**Live Demo:** https://mliberty1.github.io/oh_hell/

## Implementation Status: ✅ COMPLETE

The scorecard is fully functional and production-ready with all requested features implemented.

## Core Features Implemented

### 1. Player Management (Setup Phase)
- ✅ Add players with names (3-12 players supported)
- ✅ Drag-and-drop reordering (works on both desktop and iPad)
  - Desktop: Click and drag entire player item
  - iPad: Touch and drag the ☰ handle only (allows delete button to work)
- ✅ Delete individual players
- ✅ "Clear" button to remove all players with confirmation
- ✅ "Start Game" button (enabled when 3-12 players added)
- ✅ Scrollable player list in setup phase

### 2. Game Board (Playing Phase)
- ✅ Dynamic scorecard table that fits entire screen
- ✅ No scrolling during gameplay - automatic scaling based on player count
- ✅ 10 rounds always displayed (card counts adjusted for player count)

### 3. Card Count Logic
- ✅ Standard progression: [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
- ✅ Capped at `floor(51 / playerCount)` for 6+ players
- ✅ Examples:
  - 5 players: [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
  - 6 players: [8, 8, 8, 7, 6, 5, 4, 3, 2, 1]
  - 7 players: [7, 7, 7, 7, 6, 5, 4, 3, 2, 1]

### 4. Scorecard Cell Layout

#### First Column (Cards/Tricks)
2x2 grid layout:
```
+----------+----------+
| Card     | Bid      |
| Count    | Diff     |
| (left)   +----------+
|          | Take     |
|          | Diff     |
+----------+----------+
```
- Left (merged): Number of tricks in round
- Top-right: Bid difference (shows immediately when any bid entered, pink if all entered and non-zero)
- Bottom-right: Take difference (shows immediately when any take entered, pink if all entered and non-zero)

#### Player Columns
2x2 grid layout:
```
+----------+----------+
| Bid      | Total    |
| (blue)   |          |
+----------+ (black)  |
| Take     |          |
| (grn/red)|          |
+----------+----------+
```
- Top-left: Bid (blue)
- Bottom-left: Take (green if matches bid, red if not)
- Right (merged): Cumulative total (only shows after take is entered)
- Horizontal divider between bid and take

### 5. Score Calculation
- ✅ Automatic calculation on entry
- ✅ Rules implemented correctly:
  - Take < Bid: 0 points
  - Take = Bid: 10 + bid amount
  - Take > Bid: take amount
- ✅ Cumulative totals auto-calculated
- ✅ Totals only display after tricks taken is entered

### 6. Data Entry System (iPad Optimized!)

#### Persistent Keyboard Entry Field
- ✅ Large entry field at top-left labeled "Entry:"
- ✅ Keeps iPad keyboard visible throughout entire scoring session
- ✅ Active cell highlighted (yellow background, orange outline)
- ✅ Type in entry field → value dispatches to active cell

#### Navigation
- ✅ **Forward**: Enter value → auto-advances to next field
- ✅ **Backward**: Backspace/Delete → clears cell and goes to previous field
- ✅ **Manual**: Tap any cell to make it active
- ✅ Flow: All bids for round → All takes for round → Next round bids → etc.

#### Input Normalization
Currently commented out but available:
```javascript
// Common letter-to-number substitutions
// O, o, D, Q → 0
// l, I, i → 1
// Z, z → 2
// s, S, $ → 5
// G → 6
// B → 8
```

### 7. Validation & Feedback
- ✅ Bid/take differences show in first column
- ✅ Pink background when totals don't match card count
- ✅ Difference displayed with +/- sign
- ✅ Values validated against round card count (0 to cardCount)

### 8. Winner Determination
- ✅ Entire column highlighted green when game complete
- ✅ Supports multiple winners (ties)

### 9. Game Controls
- ✅ "Summary" button in header shows ranked standings through the last complete round
- ✅ "Restart" button in header (next to date)
- ✅ Preserves player list on restart
- ✅ Confirmation dialog before restart
- ✅ Returns to setup phase for player adjustments

### 10. Responsive Design
- ✅ Optimized for iPad display
- ✅ Dynamic scaling to fit all content on screen
- ✅ No scrolling during gameplay
- ✅ Touch-friendly input fields
- ✅ Works on desktop browsers too

## Technical Implementation

### File Structure
```
oh_hell/
├── index.html          # Complete application (47KB)
├── README.md          # Game rules and feature documentation
├── PROJECT_STATUS.md  # This file
└── LICENSES/
    └── Apache-2.0.txt
```

### Architecture
- **Single HTML file** with embedded CSS and JavaScript
- **No dependencies** - pure vanilla JavaScript
- **No build process** - open and use
- **In-memory state** - no persistence (by design)

### Key Technologies
- HTML5 Drag and Drop API (desktop)
- Touch Events API (iPad)
- CSS Grid (for cell layouts)
- CSS Transform/Scale (for dynamic sizing)
- Event Delegation

### Browser Compatibility
- ✅ Safari on iPad (primary target)
- ✅ Chrome (desktop)
- ✅ Firefox (desktop)
- ✅ Edge (desktop)

## Data Flow

### Game State Structure
```javascript
gameState = {
  phase: 'setup' | 'playing',
  players: [
    { id: string, name: string, order: number }
  ],
  rounds: [
    {
      cardCount: number,
      playerData: {
        [playerId]: {
          bid: number|null,
          take: number|null,
          total: number
        }
      }
    }
  ]
}
```

### Active Cell Tracking
```javascript
activeCell = HTMLInputElement | null  // Currently selected input field
```

## Known Behaviors

### Input Handling
1. **Keyboard entry field** is the primary input method on iPad
2. **Direct cell entry** still works but keyboard disappears after each entry
3. **Handwriting recognition** bypasses our validation (iOS limitation)
4. **Active cell highlighting** makes it clear where next entry will go

### Navigation
1. **Auto-advance** only occurs on successful entry
2. **Backspace navigation** only when entry field is empty
3. **Manual cell selection** always available by tapping cells
4. **First field** doesn't navigate backward
5. **Last field** doesn't navigate forward

## Future Enhancement Ideas

### Potential Features (Not Implemented)
1. **Local Storage**: Save game state to resume later
2. **Multiple Games**: Track multiple games/sessions
3. **Statistics**: Player win rates, average scores, etc.
4. **Export**: Download/print scorecard
5. **Undo/Redo**: Full history of changes
6. **Dark Mode**: For evening play
7. **Sound Effects**: Audio feedback on entry
8. **Multiplayer Sync**: Real-time sync across devices
9. **Custom Rules**: Configurable scoring variations

### Potential Improvements
1. **Input normalization**: Re-enable letter-to-number conversion if handwriting improves
2. **Offline PWA**: Make it installable as a Progressive Web App
3. **Accessibility**: Add ARIA labels, keyboard shortcuts
4. **Animation**: Smooth transitions between phases
5. **Help/Tutorial**: Built-in game rules and usage guide

## Development Notes

### Key Design Decisions
1. **Persistent keyboard field**: Solved iPad keyboard dismissal issue
2. **Touch events on handle only**: Allows delete button to work on iPad
3. **No scrolling in play mode**: Better UX, everything visible at once
4. **Active cell highlighting**: Clear visual feedback
5. **Dual navigation**: Both forward (enter) and backward (backspace)

### Challenges Solved
1. ✅ iPad keyboard disappearing after each entry
2. ✅ Handwriting recognition unreliability
3. ✅ Delete button not working with drag-and-drop
4. ✅ Fitting entire scorecard on screen
5. ✅ Touch vs mouse event conflicts
6. ✅ Auto-advancing through fields intelligently

### Code Organization
- **Lines 1-500**: HTML and CSS
- **Lines 501-650**: Initialization and setup phase
- **Lines 651-800**: Player management and drag-and-drop
- **Lines 801-1100**: Game board rendering
- **Lines 1101-1200**: Navigation and input handling
- **Lines 1201-1300**: Score calculation and validation

## Testing Recommendations

When resuming work, test:
1. ✅ Player drag-and-drop on iPad Safari
2. ✅ Delete button functionality on iPad
3. ✅ Keyboard entry field persistence
4. ✅ Backspace navigation
5. ✅ Score calculation accuracy
6. ✅ Winner highlighting
7. ✅ Dynamic scaling with different player counts
8. ✅ Restart preserving players

## Usage Instructions

### For Users
1. Open `index.html` in browser or deploy to GitHub Pages
2. Add 3-12 players
3. Drag ☰ handles to reorder (optional)
4. Click "Start Game"
5. Tap first bid cell to activate keyboard entry
6. Type scores in "Entry:" field
7. Use backspace to go back and correct
8. Totals calculate automatically
9. Winner highlighted in green when complete

### For Developers
1. No build process needed
2. Edit `index.html` directly
3. Refresh browser to test
4. All code is in one file for easy deployment

## License
Apache 2.0 - See LICENSES/Apache-2.0.txt

## Contact
GitHub: https://github.com/mliberty1/oh_hell
