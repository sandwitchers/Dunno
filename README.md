# Quick Edit

Select text in a SillyTavern chat message, then edit or delete just that part. No need to open the full message editor.

## Usage

1. Highlight text in any chat message.
2. Tap **edit** (pencil) or **delete** (trash) in the pill that appears below the selection.
3. The message updates in place and is saved to the chat, so the AI sees your change on the next turn.

On screens ≤600px the editor opens as a bottom sheet above the keyboard.

To turn it on or off, tap the wand button in the send form and choose **Quick Edit: On / Off**.

## How matching works

Edits are applied to the raw message source. Your selection is matched together with its surrounding text, so repeated words (for example inside a hidden `<UpdateVariable>` block) and selections that span paragraphs still resolve correctly. If a selection is ambiguous or can't be found, the edit is refused rather than guessed.

Edit and delete are disabled while the AI is streaming.

## Shortcuts

| Key | Action |
|---|---|
| `Esc` | Cancel |
| `Ctrl`/`Cmd` + `Enter` | Save |
| `Ctrl`/`Cmd` + `Z` | Undo the last delete (a few seconds) |

## Install

Extensions → Install Extension → paste:

`https://github.com/sandwitchers/Dunno`

Then refresh the page.

## Development

Pure logic lives in `util.js`. Run the tests with no framework:

    node test.mjs
