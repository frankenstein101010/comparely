# Comparely — Behavioral Specification

## Purpose

Comparely is a text comparison tool. A user pastes two pieces of text and instantly sees what changed between them, down to the individual word.

---

## Inputs

The app presents two text fields side by side:

- **Original** — the baseline text
- **Modified** — the updated text

Both fields accept multi-line text of arbitrary length. Each field displays placeholder text when empty to guide the user.

---

## Comparison

The comparison happens automatically as the user types or pastes text. There is no manual trigger — the diff output always reflects the current contents of both fields.

The comparison operates at the **word level**. It identifies the smallest set of word-level changes needed to transform the original text into the modified text. Whitespace between words is not compared, but line breaks within the original texts are preserved in the output.

---

## Output

When either text field has content, a diff output appears below the inputs. The output highlights three categories of words:

| Category    | Meaning                                      |
|-------------|----------------------------------------------|
| **Unchanged** | Words present in both texts, shown normally |
| **Removed**   | Words present only in the original          |
| **Added**     | Words present only in the modified          |

### View Modes

A toggle above the diff output switches between two display modes. Switching modes does not clear or alter the input text.

#### Side-by-Side

Two columns displayed next to each other:

- The **left column** shows the original text. Removed words are highlighted in red/pink.
- The **right column** shows the modified text. Added words are highlighted in green.
- Unchanged words appear in both columns with no highlighting.

#### Inline

A single merged view combining both texts into one stream:

- **Removed** words appear with a red/pink background and strikethrough
- **Added** words appear with a green background
- **Unchanged** words appear normally

### Summary

Below the diff output, a brief summary states how many words were removed and how many were added.

---

## Behavior Details

- The diff output updates reactively — no page reload or button press required
- Switching between Side-by-Side and Inline preserves all input text and simply re-renders the same comparison in the chosen format
- When both text fields are empty, no diff output or summary is shown
- The app runs entirely in the browser. No data is sent to any server.
