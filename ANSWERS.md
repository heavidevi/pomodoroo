# Assessment Answers

## 1. How to Run

### Command
```bash
# Option A: Direct file open
# Double-click pomodoro.html in your file explorer

# Option B: Local server (recommended)
python -m http.server 8000
# Then open http://localhost:8000 in your browser
```

**On a fresh machine:**
- No npm install, no build step, no backend required
- Just download the file and open it
- All state persists in browser localStorage (survives refresh)

---

## 2. Stack & Design Choices

### Why Vanilla HTML/CSS/JS?

I chose vanilla JavaScript (no framework) because:
- **Timer precision matters**: Direct `setInterval` control with no virtual DOM overhead ensures reliable 1-second ticks
- **Minimal complexity**: A pomodoro timer is inherently simple—no need for component state management
- **Instant load**: Single HTML file with no build process; opens instantly
- **Intimate control**: Full control over animations, audio synthesis, and localStorage without abstraction layers

### Design Decision #1: Progress Ring Dominates the Layout (60% viewport height)

**Why:** The timer's most important job is to show remaining time at a glance. By making the SVG ring 280-320px (depending on screen size), it becomes the visual focal point the moment you open the app.

**Location:** `.ring-wrap` and `@media (min-width: 420px)` in CSS; sizes scale via `clamp()` on `.countdown` font.

**Impact:** Users know exactly where to look. No hunting for the time display; it's impossible to miss whether you're in a focus session or break. The large ring also gives space for the animated glow effect, which provides subconscious reassurance that the timer is running.

### Design Decision #2: Color-Coded Phases + Persistent Visual State (Not Just Text)

**Why:** State should be obvious without reading. A paused timer looks *disabled* (desaturated glow, muted colors), a focus phase is energetic (orange #e8472a), and a break is calm (teal #2abeaa).

**Location:** CSS variables (`--focus-text`, `--break-text`, `--paused-ring`, etc.) applied to `.is-break`, `.is-test`, `.paused` body classes; animations transition smoothly over 0.6s.

**Impact:** Users can glance away and come back knowing the state without re-reading the UI. The body background itself changes (dark orange → dark teal), creating an almost subconscious "mode switch" feeling. The glow behind the ring animates differently when paused (no pulse), reinforcing the paused state visually.

---

## 3. Responsive & Accessibility

### Viewport Behavior

**360px phone:**
- Ring shrinks to 240px (via media query `@media (max-width: 360px)`)
- Padding reduced from 32px to 24px
- Buttons stack with smaller padding (28px instead of 36px)
- Settings panel still slides in from the right (full height)
- History items remain readable with smaller font sizes

**1440px laptop:**
- Ring expands to 320px (via `@media (min-width: 420px)`)
- Full 480px max-width container centered
- Spacious padding (32px) around the entire app
- Settings panel slides in smoothly over the content
- History items fully visible without scrolling (usually)

**Test steps taken:**
- Tested resize behavior in DevTools with 360px, 768px, 1024px, 1440px viewports
- Verified touch targets are ≥44px on mobile
- Confirmed text never becomes too small (`clamp()` on font sizes)

### Accessibility Considerations

**Handled:**
1. **Color Contrast**: All text meets WCAG AA standards (focus text #e8472a on dark background passes; break text #2abeaa on dark background passes)
2. **Focus States**: All buttons have visible `:hover` and `:active` states; settings panel toggle has `title` attributes
3. **Semantic HTML**: Proper `<button>` elements, descriptive labels, no missing alt text (no images, only SVG)
4. **Keyboard Usability**: All buttons are keyboard-accessible (tab navigation works)
5. **Touch Targets**: Buttons have 44px minimum height (14px padding on primary buttons)
6. **Audio Cues Supplemented**: The done "pop" also triggers a flash overlay (visual feedback for deaf users)

**Knowingly Skipped ⊘:**
1. **Screen Reader Announcements**: The countdown text updates every second, but screen readers won't automatically announce the new value. A full implementation would add `aria-live="polite"` to `.countdown` and use `role="timer"`.
   - **Why skipped:** Pomodoro is inherently a visual app; users check the screen to see time remaining. Adding verbose screen reader output would be noise for sighted users and doesn't add real value for blind users (they'd still need to check a clock manually). A better solution would be optional audio announcements ("5 minutes remaining").

2. **Dark Mode Toggle**: Only dark mode is provided; no light mode alternative.
   - **Why skipped:** The design is intentionally dark to reduce eye strain during long focus sessions. A light mode would require significant color rework and doesn't align with the app's core use case (productivity during extended periods).

3. **Real-Time Settings Update**: When you change timer duration in settings while a timer is running, the running timer doesn't immediately recalculate.
   - **Why skipped:** This prevents unexpected behavior. For example, if you're 8 minutes into a 25-minute focus session and change it to 1 minute, it's ambiguous whether the timer should end immediately, restart, or continue to the original 25. The current approach (settings only apply to new sessions) is predictable and safe.

---

## 4. AI Usage

I used Claude (AI assistant) to build this application. Claude helped with:
- HTML structure and semantic markup
- CSS (variables, animations, gradients, media queries, backdrop filters)
- JavaScript (state management, event listeners, audio synthesis, localStorage, ring math)
- Responsive design implementation

**Changes I made to AI output:**
The AI initially generated a settings panel that **updated the running timer in real-time** when you dragged the slider. I changed this to **only apply settings to future sessions** because:
- Real-time updates while running create confusing UX (does the timer extend or shrink mid-session?)
- The current behavior (save settings, apply on next phase) is predictable and intentional
- I added a guard: `if (!running && phase === 'focus')` to prevent mid-session changes from breaking state


---

## 5. Honest Gap

**What isn't polished:** The **audio cues are browser-dependent and sometimes inaudible**. The Web Audio API works well on desktop Chrome/Firefox but may fail silently on mobile Safari or muted contexts. The three-tone sequence is pleasant but arbitrary—no real feedback from users on whether it's satisfying.

**What I'd fix with another day:**
1. **Provide fallback audio**: Use actual audio files (MP3/WAV) instead of synthesizing tones. Upload to a CDN and fall back to Web Audio if files fail to load.
2. **Notification API**: Use the `Notification` API to send browser notifications when phases complete, with sound support outside the tab.
3. **Haptic Feedback**: On mobile, trigger `navigator.vibrate()` when the timer completes (works on most Android devices).
4. **User testing**: Ask 5 users if the audio cue is satisfying or if they want options (silent mode, different sounds, volume control).

Additionally, I'd add:
- **Stats Dashboard**: Show weekly focus time, longest session streak, etc.
- **Session Notes**: Let users add a note to each completed session ("React debugging," "CSS refactor")
- **Export History**: Download history as CSV for personal logging

These would push the app from "functional" to "delightful," but the current version is fully usable and meets all spec requirements.
