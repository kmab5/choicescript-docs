# Part 1: Getting Started

## 1. Introduction

### What is ChoiceScript?

ChoiceScript is a simplified programming language developed by Choice of Games (CoG). It is designed specifically for writing multiple-choice interactive novels (text-based games). Unlike standard programming languages (like Python or C++), ChoiceScript is optimized for writers. If you can write a sentence and manage a basic list, you can write in ChoiceScript.

**Key Features:**

-   **Text-First Design:** Focuses on narrative flow rather than complex rendering loops.
-   **Stat-Based Gaming:** Easily tracks player stats (Health, Charisma, Gold) to influence the story.
-   **Accessibility:** Games built in ChoiceScript are automatically accessible to screen readers.

### Choice of Games vs. Hosted Games

When you write in ChoiceScript, you are generally targeting one of two publishing labels. Knowing the difference early helps frame your project.

1.  **Choice of Games (The Main Label):** These are curated titles. Authors must pitch an outline to the company. If accepted, the author works with an editor. These games have a strict "House Style" (usually 3rd person, gender-selectable protagonist, specific design philosophy).
2.  **Hosted Games (The Indie Label):** This is an open platform. Anyone can write a game, complete it, and submit it to Hosted Games. As long as it passes technical testing and follows basic content guidelines, it will be published. There is no editorial oversight and no requirement to fit a specific style.

### Prerequisites

To start, you do **not** need a powerful computer. You only need:

-   A PC or Mac (or even a tablet with the right apps).
-   A text editor (Notepad, TextEdit, VS Code).
-   **Important:** You generally cannot use word processors like **Microsoft Word** or **Google Docs**, as they add invisible formatting characters that break code.

---

## 2. Installation and Environment Setup

There are two primary ways to set up your workspace: the **Easy Method (CSIDE)** and the **Classic Method (Manual Setup)**.

### Method A: The Recommended Way (CSIDE)

The **ChoiceScript IDE (CSIDE)** is a free, community-built application that combines a text editor and the game player into one window. It handles file management for you.

1.  **Download:** Visit the [CSIDE Github or Website](https://github.com/ChoicescriptIDE/main) and download the version for your OS (Windows/Mac/Linux), or use the Web Version directly in your browser.
2.  **Create a Project:** Open CSIDE, click the **+** (New Project) icon, and name your game.
3.  **Start Writing:** CSIDE automatically creates the necessary files. You can write code on the left and immediately press "Run" to see the game play out on the right.

### Method B: The Classic Way (Manual Download)

If you prefer using your own text editor (like Visual Studio Code, Sublime Text, or Notepad++), use this method.

1.  **Download Node.js:** (Optional but recommended for testing) or simply ensure you have a modern web browser (Firefox/Chrome).
2.  **Download ChoiceScript:** Go to the [Choice of Games GitHub repository](https://github.com/dfabulich/choicescript) and download the `.zip` file of the source code.
3.  **Extract:** Unzip the folder to your desktop.
4.  **Test:** Open the unzipped folder and double-click `index.html`. You should see a sample game appear in your browser.

### The Folder Structure

If you are using the **Classic Method**, you must understand the folder hierarchy. When you open your unzipped ChoiceScript folder, you will see several folders. The only one you need to worry about is `web`.

**The Path:** `your-folder/web/mygame/scenes/`

-   **`web/`**: Contains the engine code.
-   **`mygame/`**: This is your project directory.
-   **`scenes/`**: This is where your actual writing lives. All your `.txt` files must be saved here.

> **Pro Tip for VS Code Users:** Install the "ChoiceScript Language" extension by cmdr. This provides syntax highlighting (coloring your code commands) which makes reading your files much easier.

---

## 3. The Anatomy of a Game

A ChoiceScript game is not one giant file. It is a collection of text files working together. There are three specific file types you must understand.

### 1. `startup.txt` (The Brain)

This is the most important file in your `scenes` folder. It is the first file the game loads.

-   **Purpose:** It initializes global variables (stats), defines the list of chapters, and usually contains the Intro/Prologue of your story.
-   **Key Command:** `*scene_list`. You must list every text file in your game here, or the game will not know they exist.

**Example `startup.txt`:**

```choicescript
*title The Haunted Tower
*author Jane Doe

*create strength 10
*create leadership 10
*create gold 0

*scene_list
    startup
    chapter_one
    chapter_two
    ending

Welcome to the game. You stand before a dark tower...
```

### 2. `choicescript_stats.txt` (The Character Sheet)

This file controls what the player sees when they click the "Show Stats" button in the game menu. It does not contain story text; it only contains visual charts.

**Example `choicescript_stats.txt`:**

```choicescript
*stat_chart
    percent strength
    percent leadership
    text gold
```

### 3. Scene Files (The Body)

These are your chapters (e.g., `chapter_one.txt`, `dungeon_scene.txt`).

-   **Naming:** Filenames must contain **no spaces** (use underscores `_`) and should be all lowercase.
-   **Extension:** They must end in `.txt`.
-   **Flow:** You move between these files using commands like `*finish` (which goes to the next scene in the list) or `*goto_scene {filename}`.

### Summary of Workflow

1.  Open `startup.txt`.
2.  Define your variables (`*create`).
3.  Add your scene files to the `*scene_list`.
4.  Write your story.
5.  Run the game (click `index.html` or "Run" in CSIDE) to test.
