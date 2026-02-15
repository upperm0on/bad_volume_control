# Bad Volume Control 🔊🔇

> A minimalist, two-factor volume control interface that turns adjusting sound into emotional labor.

![Bad UI Concept](https://img.shields.io/badge/UX-Hostile-red) ![Design](https://img.shields.io/badge/Design-Monochrome-lightgrey)

## Overview 

This project reimagines the simple act of changing volume as a complex, two-factor interaction. Instead of a linear slider, volume is determined by the emotional state of a monochrome face.

- **Eyebrow Position** sets the **Volume Range** (Low, Medium, High).
- **Mouth Opening** sets the **Volume Level** within that range.

To achieve 100% volume, you must first make the face Happy (High Range) and then force its mouth open to the max (Full Scream).

## Features ✨

- **Two-Factor Authentication (for Volume)**: Volume is a combination of *Mood* and *Intensity*.
- **Dynamic Physics**: The mouth aggressively trusts forward (out of the face) as it opens, physically manifesting the scream.
- **Visual Constraints**: 
  - 😠 **Sad/Angry**: Constraints the mouth to a small opening (Whisper Mode).
  - 😃 **Happy**: Allows the mouth to open fully (Scream Mode).
- **Minimalist Aesthetics**: A flat, soul-crushing greyscale design with no visible UI controls. All interaction is direct manipulation.

## How to Use 🖱️

1. **Set the Mood (Range)**: Drag the **eyebrow** up or down.
   - 😠 Angry/Sad = Low Volume Range (0-33%)
   - 😐 Neutral = Medium Volume Range (34-66%)
   - 😃 Happy = High Volume Range (67-100%)

2. **Set the Intensity (Level)**: Drag the **mouth** lines open.
   - Opening the mouth increases volume within the current range.
   - The mouth moves physically forward as it screams louder.

3. **Despair**: Realize you just wanted to listen to music at 50%.

## Installation 🛠️

No build steps required. Just clone the repo and open the HTML file.

```bash
git clone https://github.com/yourusername/bad-volume-control.git
cd bad-volume-control
open emoji-face.html
```

## Technologies 💻

- **HTML5** & **CSS3** (Variables, Transforms, Flexbox)
- **Vanilla JavaScript** (DOM Manipulation, Event Handling)
- Zero external dependencies.

---
*Created as part of a "Bad UI" challenge.*
# bad_volume_control
