# AccessNotes — Place Accessibility Notes

A small, responsive browser app for recording accessibility features you have **personally checked** at places.

## Run it
1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. Add a place, select the features you verified, and save.

No Python, server, account, API key, or installation is required.

## Features
- Place cards with name, category, area/address, and visit notes
- Checklist of manually verified access features
- Search by place, area, category, or notes
- Filter by category and sort by latest update, name, or number of checked features
- Edit and remove saved places
- Summary counts for places and checked features
- Responsive layout for desktop and mobile
- Saves data in browser `localStorage`

## Accessibility feature checklist
Step-free entrance, wheelchair ramp, wide doorways, accessible elevator, accessible restroom, accessible parking, handrails, seating, tactile/braille signage, audio assistance, visual/high-contrast signage, and quiet space.

## Data and limitations
- Data stays in the browser profile on the device where it was entered. It is not synced or backed up online.
- Clearing browser site data may erase the directory. Export/backup is not included in this simple version.
- A checked item means it was manually observed by the person entering the note. It is not an official inspection, certification, or guarantee that a place is accessible for every visitor.
- Add specific context in Visit notes (for example, ramp steepness, doorway width, restroom location, or temporary obstructions).

## Project structure
```text
Place_Accessibility_Notes/
├── index.html
├── README.md
└── static/
    ├── app.js
    └── style.css
```
