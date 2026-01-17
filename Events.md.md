# Events Page (Home)

The Events page is the main landing page of UmaTools. It helps you identify in-game events and shows you the optimal choice for each event option.

## Overview

When training an Uma, various events pop up with multiple dialogue choices. Each choice gives different rewards (stats, skills, energy, mood, etc.). This page helps you quickly identify which option gives the best rewards.

## Features

### Event Search

Type an event name in the search box to find it in the database. The search will display:

- **Event Name**: The full name of the event
- **Options**: All available dialogue choices
- **Rewards**: What each option gives you (stats, skills, hints, etc.)
- **Recommendation**: A badge highlighting the best choice based on reward value

### OCR Screen Capture

The standout feature of this page is the ability to automatically read event names from your game screen.

#### How to Use OCR

1. Click **"Capture Screen for OCR"**
2. A window picker will appear - select the window where your game is running
3. The tool will continuously scan the selected area for event text
4. When an event is detected, results automatically appear

#### Scan Delay Settings

You can configure how often the tool scans for new events:

- **3 seconds**: Faster scanning, more responsive
- **5 seconds**: Balanced option (default)
- **10 seconds**: Slower scanning, less resource usage

Your scan delay preference is saved and persists between sessions.

### Recommendation System

The recommendation system scores each event option based on the rewards it provides:

- Stats boosts (Speed, Stamina, Power, Guts, Wisdom)
- Energy recovery
- Mood improvements
- Bond increases
- Skill hints

The option with the highest score gets a **"Recommended"** badge. If multiple options tie for the best score, no recommendation is shown.

## Tips

- Keep the OCR window positioned over the event dialogue area for best results
- If OCR isn't detecting text correctly, try adjusting your game window size or brightness
- You can still manually search for events if OCR isn't working for you

## Troubleshooting

**OCR not detecting events?**
- Ensure your game window is visible and not minimized
- Check that the event text area is within the captured region
- Try a slower scan delay if events are changing too quickly

**Event not found?**
- Try typing fewer words from the event name
- Check for typos in your search
- Some newer events may not be in the database yet
