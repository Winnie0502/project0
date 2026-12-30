# What's Inside a Game Controller? (Project 0)

**Jiawanning Li**

**Demo video:** [Watch the video](demo%20video.mp4)

## Short note

What's Inside a Game Controller? is an interactive web page in two parts. In Part 1, visitors click six parts of a controller. Each part moves out, and a card explains what it does. In Part 2, two hands hold the controller. Every press breaks it a little more, until it goes into the bin. Then the page shows real numbers about e-waste in the UK. I drew every frame myself, and I used HTML, CSS, JavaScript and JSON to make the page. Next, I would add a second ending, where visitors can repair the controller. I also want to show more kinds of controllers.

## How it works

1. I drew the controller coming apart in 11 frames, and split it into six parts.
2. Each part has its own sprite sheet, which is one long picture with 11 frames in a row.
3. A click adds the class `apart` to the part. Then CSS moves the picture one frame at a time.
4. Part 2 uses another sprite sheet with 12 frames. Each press shows the next frame.
5. The words and numbers are in JSON files, so I can change them without changing the code.

## How to run it

The page loads JSON files, so it needs a local server. It does not work if you double-click `index.html`.

1. Open a terminal in this folder.
2. Run:
   ```
   python3 -m http.server 8000
   ```
3. Open http://localhost:8000 in a browser.

**To use the "Ask the model" button**, you need Node.js and an Anthropic API key:

1. Stop the first server with Ctrl + C.
2. Make a file called `.env` in this folder, with your own key inside:
   ```
   ANTHROPIC_API_KEY=your-key-here
   ```
3. Run:
   ```
   node server.js
   ```
4. Open http://localhost:8000 in a browser.

Keep the `.env` file on your own computer. Do not upload it.

This button does not work on the online page, because it needs the local server.

## Files

| Folder or file | What is inside |
|---|---|
| `index.html` | Part 1: take the controller apart |
| `part2.html` | Part 2: Used. Broken. Binned. |
| `style.css` | The look of the page and the frame animation |
| `script.js` | Code for Part 1 |
| `story.js` | Code for Part 2 |
| `server.js` | Local server for the "Ask the model" button |
| `data` | The words and numbers (JSON) |
| `assets` | My drawings (sprite sheets) |
| `demo video.mp4` | Demo video |
| `p0Pictorial.pdf` | Pictorial |

## Required software

- A web browser
- Python 3, or any other local server
- Node.js and an Anthropic API key (only for "Ask the model")
- No other libraries. The fonts come from Google Fonts.

## How I used AI

- The page starts from our class template.
- Claude helped me with the code for Part 2.
- When I did not understand some basic code, I studied it or asked AI to explain it.
- The "Ask the model" button uses Claude to answer questions about each part.
- I drew all the pictures. The look of the page and the story are my own work.

## References

1. House of Commons Environmental Audit Committee (2020) *Electronic Waste and the Circular Economy*. Available at: https://publications.parliament.uk/pa/cm5801/cmselect/cmenvaud/220/22005.htm (Accessed: 28 December 2026).
2. iFixit (no date) *DualSense Controller*. Available at: https://www.ifixit.com/Device/DualSense_Controller_V3 (Accessed: 28 December 2026).
