<div align="center">

# LOST. 🎀

### *Somewhere, the internet never forgot.*

**A tiny love letter to the old internet—made with nostalgia, pixels & a little bit of magic.** 💌

[![HTML5](https://img.shields.io/badge/HTML5-E7DEC9?style=for-the-badge&logo=html5&logoColor=080811)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-A78BFA?style=for-the-badge&logo=css3&logoColor=080811)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/Vanilla_JS-67E8F9?style=for-the-badge&logo=javascript&logoColor=080811)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

*For the girl who romanticizes old computers, late-night playlists, glittery profiles, and tiny corners of the internet.* 🌙

</div>

---

## ♡ Welcome, pretty explorer!

**LOST.** is an interactive digital museum disguised as a mysterious old computer.

Somewhere between dial-up tones and glowing CRT screens, the old internet became a hidden world of abandoned websites, unfinished conversations, forgotten objects, and memories waiting to be found.

This project invites you to explore that world—not just by scrolling, but by opening windows, playing games, recovering secret files, and leaving your own little **digital footprint**.

> No accounts. No tracking. No algorithms.
> Just curiosity, nostalgia, and a soft spot for the human web. 🌷

---

## 🎀 What’s inside?

### 🖥️ The Forgotten Desktop

A tiny fictional operating system living inside the museum.

- Double-click desktop icons to open programs
- Drag windows by their title bars
- Minimize, restore, focus, stack, and close windows
- Use the working Start menu and taskbar
- Choose from three desktop wallpapers
- Enjoy a touch-friendly stacked-window layout on mobile

### 🧠 The Memory Engine

The archive quietly remembers your discoveries using LocalStorage.

Your **Digital Footprint** tracks:

- ♡ Favorite memories
- 🌐 Websites explored
- 🗝️ Secrets unlocked
- 🕹️ Games played
- 📀 Internet eras visited
- ✨ Overall archive completion

Everything stays in your browser. No personal data is collected.

### 🗂️ Forgotten Website Exhibits

Explore interpretive recreations inspired by:

- GeoCities
- Netscape Navigator
- Internet Explorer
- Yahoo
- Early Google
- Blogger
- MySpace
- Early YouTube

Each exhibit includes historical context, a recreated interface, and an archival note. These are **interpretive recreations**, not the original live websites.

### 🕹️ The Lost Arcade

Four fully playable browser games:

| Game | How it feels |
|---|---|
| 🐍 Snake | A little stressful, very nostalgic |
| 🃏 Memory Match | Six pairs and a test of your memory |
| ⚡ Reaction Test | Wait for green. Try not to get too excited. |
| 🔢 Number Guess | Find the secret number from 1 to 100 |

Includes keyboard controls, touch controls, restart buttons, sound effects, game-over states, and persistent best scores.

### 💬 Old Messenger

A fictional, completely offline messenger with:

- Online and offline contacts
- Custom status messages
- Typing indicators
- Message timestamps
- Simulated conversation replies
- Retro notification sounds

No real people or external messaging services are connected.

### 📼 The Digital Object Archive

Search and filter a collection of:

- Floppy disks
- CD-ROMs
- CRT monitors
- Vintage keyboards
- Dial-up modems
- Early mobile phones
- Compact digital cameras
- Retro desktop operating systems

Every object has a CSS illustration, historical description, approximate period, and an interesting fact.

### 🔊 The Sound of the Old Internet

Original sounds synthesized with the **Web Audio API**:

- Dial-up-inspired handshake
- Mechanical keyboard
- Retro notification
- Startup chime
- Arcade power-up

Includes volume control, mute, stop, and saved sound preferences. Audio never autoplays without your permission.

### 🗝️ Unknown Files

Five secret documents are hidden behind real exploration conditions.

Recover every primary fragment to wake **Unknown.exe** and discover the archive’s final fictional message.

> Tiny spoiler: curiosity is more useful here than luck.

---

## 🌸 Getting Started

No installation, package manager, build step, or magical command-line ritual required.

### Option 1: Open directly

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Press **Skip intro** if you’ve visited before—or enjoy the little boot sequence.
4. Start exploring, pretty archivist. ♡

### Option 2: Use a local server

If you prefer a local development server:

```bash
# Python 3
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

You can also use the VS Code Live Server extension.

---

## 🕹️ Controls

| Action | Control |
|---|---|
| Open a desktop program | Double-click its icon |
| Open a program on mobile | Tap its icon |
| Open with keyboard | Focus an icon and press `Enter` |
| Move a desktop window | Drag its title bar |
| Minimize / restore | Use window and taskbar buttons |
| Snake movement | Arrow keys, `WASD`, or touch pad |
| Flip a memory card | Click or tap |
| Reaction Test | Click or tap after the panel turns green |
| Submit a number guess | Type a number and press `Enter` |
| Close a modal or menu | Press `Escape` |

---

## 📁 Project Structure

The current working build intentionally uses a single-file architecture:

```text
the-lost-internet/
│
├── index.html       # Markup, design system, modules & interactions
└── README.md        # You are here ♡
```

JavaScript responsibilities are separated into clear modules inside `index.html`:

```text
Boot
Interface
Modal
Timeline
Gallery
SoundEngine
Arcade
Chat
Archive
Desktop
MemoryEngine
Ambient
```

---

## 🎨 Design Notes

### Palette

| Color | Hex |
|---|---|
| Midnight Black | `#080811` |
| Deep Navy | `#101027` |
| Vintage Cream | `#E7DEC9` |
| Electric Violet | `#A78BFA` |
| Neon Cyan | `#67E8F9` |
| Digital Pink | `#FF83CF` |
| Terminal Green | `#A3E635` |

### Typography

- **Space Grotesk** — editorial headings
- **DM Mono** — system labels and technical details
- **Press Start 2P** — tiny retro accents

### Motion

Subtle CRT scanlines, glowing screens, floating objects, window transitions, and responsive pointer depth create the atmosphere without turning the page into a neon disco.

`prefers-reduced-motion` is respected.

---

## 💾 Browser Storage

The museum saves only gameplay and exploration preferences:

- Favorite and visited exhibits
- Selected internet era
- Recovered secrets and exploration activity
- Games played and best scores
- Desktop wallpaper
- Messenger status
- Sound selection, volume, and mute preference

No cookies, analytics, accounts, or personal-data collection.

To reset the archive, clear this site’s LocalStorage in your browser’s developer tools.

---

## ♿ Accessibility & Responsive Care

- Semantic HTML structure
- Keyboard-accessible controls and dialogs
- Visible focus states
- ARIA labels and live regions where useful
- Reduced-motion support
- Touch-friendly arcade and desktop controls
- Responsive layouts for mobile, tablet, laptop, and desktop
- No external JavaScript libraries or frameworks

---

## 🧪 A Sweet Little Testing Checklist

- [ ] Open, drag, minimize, restore, and close desktop windows
- [ ] Change the wallpaper and reload the page
- [ ] Search the exhibits and save three favorites
- [ ] Visit all three internet eras
- [ ] Play all four arcade games
- [ ] Send a message to a fictional online contact
- [ ] Search the digital object archive
- [ ] Play, pause, mute, and adjust a synthesized sound
- [ ] Recover all five primary secret files
- [ ] Run `Unknown.exe`
- [ ] Test at 360px, 390px, 768px, 1024px, and 1440px

---

## 🛠️ Built With

- HTML5
- CSS3
- Vanilla JavaScript
- JavaScript ES Modules
- LocalStorage
- Web Audio API
- Canvas API
- IntersectionObserver
- Pointer Events
- A completely normal amount of emotional attachment to old computers

---

## 🌙 Historical & Creative Note

This museum blends documented internet history with fictional storytelling.

Historical exhibits are interpretive and should not be mistaken for original services. Secret documents, Unknown.exe, messenger contacts, and the final transmission are fictional. No proprietary recordings, original website assets, or copyrighted audio are used.

---

## 💌 Credits

Designed and developed with too much nostalgia, a fondness for tiny pixels, and the belief that the web felt special because people made it feel that way.

**Made for the girl who still thinks old computers are kind of romantic.** 🎀

---

<div align="center">

### **LOST.**

*Every website had a world.*
*Every visitor left a trace.*
*Every memory deserves to be remembered.* ♡

</div>
