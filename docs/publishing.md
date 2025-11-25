# Part 6: Polishing and Finalizing

Writing the story is only half the battle. To turn a manuscript into a functional piece of software, you must implement meta-features (like achievements) and rigorously test for bugs.

## 14. Achievements

Achievements are a staple of modern gaming. In ChoiceScript, they serve as rewards for finding secret paths or accomplishing difficult tasks.

### Defining Achievements

Achievements must be defined at the bottom of your `startup.txt` file. You cannot define them in scene files.

**Syntax:**
`*achievement [codename] [visible] [points] [Title]`
`    [Description]`

-   **Codename:** A unique internal ID (no spaces, e.g., `killed_dragon`).
-   **Visible:** `visible` (player can see it before unlocking) or `hidden` (shows as "Hidden Achievement" until unlocked).
-   **Points:** usually 10, but can be any number.
-   **Title:** The name the player sees.
-   **Description:** The text explaining how they got it (indented on the next line).

**Example in `startup.txt`:**

```choicescript
... (End of scene_list) ...

*achievement escaped_dungeon visible 10 Free at Last
    You successfully escaped the dungeon without being seen.

*achievement found_secret hidden 10 Master Detective
    You found the hidden trapdoor in the library.
```

### Granting Achievements

To give the player the achievement during the game, use the `*achieve` command followed by the codename.

**Example in `chapter_one.txt`:**

```choicescript
You slide through the window and land on the grass outside. You made it!
*achieve escaped_dungeon
```

*Note: If a player plays the game again, the `*achieve` command will simply be ignored if they already have the achievement.\*

---

## 15. Testing and Debugging (Crucial)

ChoiceScript provides two powerful automated tools to help you find bugs. You should run these frequently, not just at the end of development.

### 1. Quicktest (`quicktest.html`)

**What it does:** It scans every line of code in your game to check for syntax errors. It ensures that variables are created before being used and that indentation is correct.
**Speed:** Very Fast (Seconds).
**How to use:**

-   **CSIDE:** Click the "Quicktest" button in the toolbar.
-   **Manual:** Open `quicktest.html` in Firefox (Chrome may require special settings due to security restrictions).

**Common Errors caught by Quicktest:**

-   `Non-existent variable 'strengthh'` (Typo).
-   `Falling out of a *choice` (Forgetting a `*goto` or `*finish`).
-   `Invalid indent` (Mixing spaces and tabs).

### 2. Randomtest (`randomtest.html`)

**What it does:** It simulates a "monkey at a typewriter." It plays your game thousands of times, picking random choices at every interval.
**Speed:** Slow (Minutes to Hours).
**Why use it?** It finds logic errors that Quicktest misses. For example, if a player enters a loop and can never escape, or if a variable drops below 0 causing a crash in FairMath.

**How to use:**

-   **CSIDE:** Click the "Randomtest" button. You can choose how many "seeds" (iterations) to run. Start with 10 or 100.
-   **Manual:** Open `randomtest.html`.

### The `*bug` Command

Sometimes, you want to ensure the game _never_ reaches a certain point. Use the `*bug` command to intentionally crash the game with a message if the player reaches a line of code that should be impossible.

```choicescript
*if (gender = "male")
    "Hello sir."
*elseif (gender = "female")
    "Hello ma'am."
*else
    *bug logic error: gender variable is corrupted or non-binary not handled here.
```

_If the game hits this line during Randomtest, it will stop and show you the error message._

---

## 16. Best Practices

Writing interactive fiction requires a balance between good prose and clean code.

### 1. Commenting Your Code (`*comment`)

Code that makes sense today might be confusing in six months. Use comments to leave notes for yourself. These lines are ignored by the game engine.

```choicescript
*comment This section checks if the player romanced the Prince.
*if (romance_prince)
    ...
```

### 2. Managing the "Wall of Text"

Reading on a screen (especially a phone) is different from reading a book.

-   **Break it up:** Avoid paragraphs longer than 4-5 sentences.
-   **Use `*page_break`:** Don't make the player scroll endlessly. A good rule of thumb is 1-3 paragraphs per screen.
-   **Formatting:** Use `[i]`italics`[/i]` for emphasis, but don't overuse bold or caps.

### 3. Avoiding "Spaghetti Code"

"Spaghetti Code" is messy, tangled logic that is hard to read.

-   **Use Subroutines:** If you write the same snippet of code (like a combat calculation) more than twice, turn it into a `*gosub`.
-   **Booleans vs. Strings:** Instead of creating `met_bob`, `met_alice`, `met_charlie`, consider a numeric variable or string if they are mutually exclusive.
-   **Indentation Hygiene:** Keep your indentation consistent. If you find yourself indented 10 levels deep (tabs moving way to the right), consider rewriting that section using `*goto` to jump to a new label to reset the indentation level.

### 4. The Checkpoint System

ChoiceScript does not have a built-in "Save/Load" system for players (except in published versions on Steam/App Stores, which save progress automatically).

-   **Author Tip:** During testing, create a "Debug Menu" at the start of the game that lets you jump to Chapter 3 or Chapter 5 instantly, so you don't have to play Chapter 1 every time you want to test the ending.

```choicescript
*label startup
*choice
    #Play the game normally.
        *goto prologue
    #Skip to Chapter 3 (Debug).
        *set strength 50
        *set gold 100
        *goto_scene chapter_three
```
