# Pomodoro Timer

A minimal, polished Pomodoro timer with real-time countdown, audio cues, and daily session history. Built with vanilla HTML, CSS, and JavaScript.

## How to Run

### Option 1: Local File (Simplest)
1. Download or clone this repository
2. Open `pomodoro.html` directly in your browser (double-click the file, or right-click → Open with Browser)
3. Start using the timer


### Option 2: Local Server (Recommended for consistency)
```bash
# Using Python 3
python -m http.server 8000

# Or using Python 2
python -m SimpleHTTPServer 8000

# Or using Node.js (if installed)
npx http-server
```
Then open `http://localhost:8000` in your browser.

### Option 3: Vercel deployed
1. Click on **https://pomodoroo-wy76.vercel.app/**



## Features

- **Configurable Timers**: Adjust focus (1-60 min), break (1-30 min), and test (1-60 min) durations in Settings
- **Smart Playback**: Start, pause, resume, or reset at any time
- **Audio Feedback**: Different tone sequences for focus completion, break completion, and test completion
- **Daily History**: Automatically tracked and persists across page reloads
- **Responsive Design**: Works seamlessly on 360px phones through 1440px+ desktops
- **Visual Clarity**: Clear phase indication with color-coded UI and animated progress ring
- **Auto-Transition**: Automatically advances to next phase with 1.2s delay for acknowledgment

## Keyboard & Controls

- **Start/Pause**: Click the "Start"/"Pause" button or use the UI controls
- **Reset**: Return to initial focus timer
- **Break/Test**: Jump directly to break or test phase
- **Settings**: Click the ⚙ icon to adjust timer durations (changes persist)
- **Clear History**: Reset today's session history

## Tech Stack

- **HTML5**: Semantic structure with SVG-based progress ring
- **CSS3**: CSS variables, animations, gradients, backdrop filters
- **Vanilla JavaScript**: No dependencies; ~400 LOC with event listeners and localStorage

## Data Persistence

- **Session History**: Stored per calendar day in `localStorage` (key: `pomodoro_history_v2`)
- **Settings**: Focus, break, and test durations saved in `localStorage` (key: `pomodoro_settings_v1`)
- History and settings automatically reset on new calendar days / app reload respectively

## Browser Compatibility

Works on all modern browsers supporting:
- ES6+ JavaScript
- CSS Grid & Flexbox
- SVG
- localStorage
- Web Audio API (for audio cues)

Tested on Chrome, Firefox, Safari, and Edge.

## Design Philosophy

The app prioritizes **immediate visual feedback** and **satisfying interactions**. Every state change is signaled through color, animation, or sound. The progress ring dominates the viewport, making it impossible to miss your remaining time at a glance.
