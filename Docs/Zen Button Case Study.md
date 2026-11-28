# Zen Button: Case Study

*A tiny desktop companion that turns a wallpaper idea into a moment of calm.*

|  |  |
| --- | --- |
| **Project** | Zen Button, a floating desktop app that shows a calming quote on click |
| **Role** | Designer and developer (Solo) |
| **Origin** | Beyond Apogee, where I explored coding, robotics teaching and smart-device concepts |
| **Stack** | Python, Tkinter, ttkbootstrap (theme: cosmo), ctypes (Windows), Figma for the original concept |
| **Shape** | Single-file desktop app (`app.py`), roughly 530 lines, no external services |
| **Platform** | Windows-first desktop app |

## TL;DR

I kept losing focus while working. I didn't need a productivity system, just a small interruption that let me pause, reset and return. I designed a button on a wallpaper in Figma, then taught myself Tkinter to make it real. The result is an always-on-top, borderless desktop widget: click the button and a quote floats up, stays for a few seconds, then quietly disappears.

## 1. Background and problem

At Beyond Apogee I worked across several areas: coding, teaching robotics, developing smart-device concepts, and soldering SajiloBot boards. It was a great place to experiment, but I had one problem I couldn't solve with technology I already knew: **staying focused**. I would drift, get bored, and move away from the things I wanted to finish.

The insight was that I didn't need a blocker, a timer or a dashboard. Sometimes all I needed was a small pause, something that helped me reset my thoughts and come back with a little more clarity.

**Problem statement:** *How might I give myself a lightweight, non-demanding way to pause and reset during work, without adding another app that competes for my attention?*

## 2. Goals and design principles

- **Quiet by default.** It should wait silently and never push notifications, sounds or reminders.
- **One action.** One click gives one moment of calm. No menus are needed to get value.
- **Always within reach.** It floats on top of other windows so it is available when focus slips.
- **Stay out of the way.** The quote disappears on its own; nothing needs to be dismissed.
- **Simple on purpose.** No accounts, no network, no database. A beginner-friendly stack I could finish and ship.

## 3. Development story

### Phase 0: The wallpaper that didn't exist

The first version of Zen Button wasn't software. It was a wallpaper I designed in Figma: a simple button on one side of the screen with a name, *Zen Button*. It was a button I wished existed, a small escape from mental fatigue, a moment of calm, and maybe a spark of creativity.

### Phase 1: Bringing the imaginary button to life

I knew some basic Python, so I decided to see if I could make the button real. I learned Tkinter along the way and turned the wallpaper into a working desktop application. The first implementation was deliberately simple: **100 hand-collected quotes** and a button that showed one at random.

### Phase 2: The no-close-button decision

I made an unusual design choice: no conventional close button. The window is borderless and stays on top, so Zen Button is *there when I need it and silent when I don't*. It can only be closed from the taskbar or Task Manager. It was never meant to demand attention.

### Phase 3: Making it feel like part of the desktop

Once the core loop worked, the project grew into a more polished widget:

- A **glass-style button** and a soft theme using ttkbootstrap (cosmo), replacing default Tkinter look-and-feel.
- A **leaf icon** in a draggable top strip, so the widget can be repositioned without a title bar.
- A **floating quote popup** that is borderless, semi-transparent, always on top, and auto-dismisses after 3.5 seconds.
- A **settings panel** (opened from the leaf) for popup transparency, quote font size, and a lock/unlock switch for dragging the popup.
- A **custom taskbar identity** (AppUserModelID) and window icon so it behaves like a real Windows app.

### Phase 4: Sharing it

Today I'm proud to share this little experiment with the world. It is a simple Python app, but it represents something I deeply enjoy about engineering: noticing a small problem in everyday life and solving it with whatever knowledge and tools I have.

## 4. App workflow

The app has one core loop (click, quote, auto-dismiss) and one optional side path (settings). The diagram below shows how a session flows, and the table lists what happens at each step.

&#91;embedded content: app workflow · core click loop plus optional settings path\]

The core loop runs along the top and right; the settings path is optional and only changes how the next popup looks.

| Step | Trigger | What happens |
| --- | --- | --- |
| 1. Launch | User starts `app.py` | Sets the Windows app identity, creates the themed root window, applies the icon, and centers the borderless, always-on-top widget (320x120, 96% opacity). |
| 2. Idle | None | The widget waits. Nothing animates, nothing notifies. |
| 3. Click | User presses **Zen Button** | `do_magic()` runs. If the quote list were empty, a hint dialog appears; otherwise a random quote is chosen. |
| 4. Replace | A quote is already showing | The old popup is destroyed so quotes never stack. |
| 5. Show | Always | A borderless popup is created with the current opacity and font size, placed at the remembered position (or screen center), and resized to fit the text. |
| 6. Auto-dismiss | 3.5 seconds later | The popup saves its position and destroys itself. State is reset, back to idle. |
| 7. Customize (optional) | User clicks the leaf icon | The settings panel opens: lock/unlock popup dragging, transparency (0.30 to 1.00), font size (8 to 30). Changes apply live to any visible popup. |
| 8. Move (optional) | Drag the top strip, or drag the popup while unlocked | The widget or popup follows the cursor; the popup position is remembered for next time. |

## 5. Architecture and implementation

Zen Button is intentionally a **single-file, event-driven desktop app**. There is no backend, no persistence layer and no build step. Tkinter's main loop owns the lifecycle, and module-level state holds the user's current preferences. The diagram below maps the layers; the tables describe each piece.

&#91;embedded content: architecture · 4 layers in one file\]

Read it top to bottom: windows send events to the logic functions, which read and write shared state, all driven by Tkinter's loop.

### Layers

| Layer | Responsibility | Implementation |
| --- | --- | --- |
| Presentation | Main widget, quote popup, settings panel | `tb.Window` (root), `Toplevel` windows, `tb.Button`, `tk.Canvas` leaf icon, `tk.Scale` sliders |
| Interaction | Clicks, drags, slider changes | Tk event bindings (`ButtonPress-1`, `B1-Motion`, `ButtonRelease-1`) and widget `command=` callbacks |
| Logic | Pick a quote, manage popup lifecycle, apply settings | `do_magic()`, `resize_quote_popup()`, `apply_popup_appearance()`, `close_popup()` |
| State | Preferences and live window references | Module-level globals (see below) |
| Data | The quote library | A plain Python list, `zen_quotes`, about 100 distinct quotes |
| Platform | OS integration | `ctypes` call for the Windows AppUserModelID; `iconbitmap` for the icon; borderless windows via `overrideredirect` |

### State model

| Variable | Default | Purpose |
| --- | --- | --- |
| `popup_alpha` | 0.92 | Popup transparency, set by the settings slider |
| `popup_font_size` | 11 | Quote font size, set by the settings slider |
| `popup_locked` | True | Whether the popup can be dragged |
| `popup_position` | None | Last popup location, so it reappears where the user left it |
| `active_popup`, `active_quote_label`, `active_quote_font` | None | References to the currently visible popup and its text, used for live updates |
| `settings_window`, `lock_button` | None | References to the settings panel so it opens once and updates in place |

### Key functions

| Function | Role |
| --- | --- |
| `do_magic()` | Core action: picks a quote, replaces any existing popup, builds the new one, schedules auto-close |
| `resize_quote_popup()` | Wraps text at 320 px and grows the popup height to fit larger fonts (minimum 100 px) |
| `apply_popup_appearance()` | Pushes opacity and size changes to a visible popup immediately |
| `start_popup_move` / `move_popup` / `stop_popup_move` | Drag handling, active only while the popup is unlocked |
| `open_settings()` / `close_settings()` | Builds and tears down the settings panel; re-opening an existing one just raises it |
| `toggle_popup_lock()` / `update_lock_button()` | Flip the lock and refresh the button label and style |
| `update_transparency()` / `update_font_size()` | Slider callbacks that update state and apply it live |

## 6. Key decisions and trade-offs

| Decision | Why | Trade-off |
| --- | --- | --- |
| Borderless windows with no close button | Keeps the widget calm and persistent, in the spirit of the original wallpaper | Quitting requires the taskbar or Task Manager; a discreet quit option would improve usability |
| Always-on-top | Available at the exact moment focus slips | Occupies screen space permanently |
| Auto-dismissing popup (3.5 s) | The interruption is brief and needs no action | Long quotes have limited reading time |
| Offline, local quote list | Zero dependencies, instant, private | Adding quotes means editing the code |
| Globals instead of classes | Fastest path for a first Tkinter project | Harder to test and extend as features grow |
| ttkbootstrap on top of Tkinter | Modern look with very little code | One extra dependency |
| Unlocked-by-choice dragging | Prevents accidental movement while keeping customization possible | One more setting to discover |

## 7. Challenges and how I solved them

- **Learning a GUI toolkit from scratch.** I started with Tkinter basics and grew the app one feature at a time, from button to popup to settings.
- **Making a window feel like a widget.** Removing the title bar breaks native dragging and closing, so I rebuilt dragging with custom mouse bindings on a top strip and on the popup.
- **Popup lifecycle bugs.** Clicking quickly could stack popups or leave stale timers. The fix is to destroy any existing popup first, and to make the close routine check that the popup still exists and is still the active one.
- **Text that fits any font size.** A fixed-size box clipped large text, so the popup measures its label's requested height and resizes after every change.
- **Feeling like a real app on Windows.** Setting an explicit AppUserModelID and window icon gives it its own taskbar identity instead of appearing as a generic Python process.
- **Keeping the scope small.** The temptation was to add timers, streaks and notifications. Holding to the original principle (be there when needed, silent when not) kept it focused.

## 8. Outcome

Zen Button shipped as a working, polished desktop app that does exactly one thing well. It validated the idea that a small, quiet, intentional interruption can help reset focus, and it took a concept from a Figma wallpaper to running software with a stack I was still learning.

## 9. What I learned

- A **tiny, well-defined problem** is a great way to learn a new tool end to end.
- **Design can come first.** Starting from a mockup gave me a clear target to build toward.
- **Constraints are features.** Removing the close button and avoiding notifications defined the product's personality.
- **Small UX details matter**: live-updating sliders, remembered position, and graceful popup replacement make a simple app feel considered.

## 10. What's next

- **Discreet quit option**, such as a right-click menu or a small tray icon, while keeping the calm default.
- **Persist settings** (opacity, font size, position, lock state) in a small JSON file so they survive restarts.
- **Move quotes to an external file** so anyone can add their own without touching code, and remove the handful of duplicates.
- **Optional gentle prompts**, such as a breathing animation or a user-set interval, strictly opt-in.
- **Refactor into a class-based structure** to make the code easier to test and extend.
- **Packaging**, such as a PyInstaller build with an installer, so non-developers can run it without Python.

> *Sometimes, a small button can make a big difference.*
