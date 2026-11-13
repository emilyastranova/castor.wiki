A snapshot is a picture of terminal output or code for a report, like a code screenshot tool: a window on a background, with colours, highlighted lines and anything sensitive hidden. You can make one from:

- **A job's output**: the camera in a card's console (below).
- **Any text**: the **Snapshot** page in the navigation. Paste or type code or terminal output; the picture follows as you type, and terminal colour codes in pasted text work.
- **A card**: **New snapshot** on its Attachments tab, for text you want to keep on the card.
- **A code block**: every code block in comments, posts, notes and descriptions has a camera next to its copy button. It opens with the code and the block's language (a ```` ```bash ```` block is highlighted as Bash).

## Snapshots of text

The text box is the snapshot's text. **Highlight lines** takes line numbers (`2, 4-6`). **Hide selection** hides the selected text wherever it appears, even after you edit (it's listed as “that text” under **Hide everywhere**). Everything under the look below works the same.

## Snapshots of a job's output

**Snapshot** (the camera in a card's console) makes a picture of a job's output. Select lines in the console first to start with just those, or start with all of it. A preview shows the picture as it will be, with the output underneath to work on:

- **Lines**: click a line number to start there, Shift-click to end there, Ctrl-click (Cmd-click) to highlight a line (a tinted band with a bar at its edge). **All of it** shows everything again.
- **Hiding**: select text in the output and press **Hide selection**, or hide every match everywhere: **IP addresses**, **Email addresses**, **Hashes**, or any regular expression. Patterns cover the command line too. Hidden text isn't in the picture at all, only a bar where it was.
- **Editing**: **Edit text** turns the chosen lines into an editor, and the picture follows as you type (to trim noise, fix a typo, or shorten a long line). Edited characters keep the colours of what was in their place, and text you hid stays hidden wherever it still appears. **Undo edits** brings back the output as it ran; while the text is edited, the lines are fixed. The command line isn't edited with it: hide what's in it with a pattern, or turn it off.
- **Syntax highlighting**: **Auto-detect** (it says what it thinks the output is, and leaves it alone when it isn't sure), a language of your choice, or **None** for the terminal's own colours. It only colours what the terminal left uncoloured, so a tool's own colours and red error output stay. The command line is highlighted as a shell command.
- **Look**: a title, **Colours** (*Console*, dark; *Paper*, light, for print; or *Your Castor theme*, kept with the snapshot so it doesn't change with your theme later), **Frame** (a window, a title bar, or none), **Background** (gradient, solid or transparent, with the colours to make it of), text size, padding (any number of pixels), the column to wrap at, and **Picture size** (2× is sharp on screens; 3× for print). Switches show the command as a prompt line first, line numbers, and Castor's own lines (such as `[castor] exit code 0`, even when it ends up on the same line as the output). The look you last used, including the hide patterns, is what your next snapshot starts with, in that browser.

Then **Copy** (the picture, ready to paste into a document such as Google Docs or Word), download a **PNG** or an **SVG**, or **Attach to card** (operators). An attached snapshot is an ordinary picture on the card (it can go in comments, notes and timeline exports), with a camera button that opens it again with everything as it was: **Save** changes it in place, so wherever it's shown shows the new picture, and **Attach as new** keeps both. Changing one is in the card's history.

The picture comes from the job's stored output, replayed in the same terminal emulator as the console, so colours, progress bars and interactive programs look as they did there. It's drawn in your browser; nothing is sent anywhere until you attach it.

## Remembered look

The look you last used (colours, frame, background and its colours, sizes, padding, wrap, switches and hide patterns) is what your next snapshot starts with, in that browser. The language is remembered only when you pick it yourself, not when it came from a code block.

## See also

- [Jobs and Output](Jobs-and-Output): the console
- [Cards](Cards): attachments
