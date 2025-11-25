# Part 8: Deployment and Hosting

## 1. Preparation: Compiling Your Game

Before you can upload your game to a general website, you need to turn your text files and the ChoiceScript engine into a single, playable file.

### Method A: Using CSIDE (Easiest)

If you are using the ChoiceScript IDE:

1.  Open your project.
2.  Click the **Export** button (usually an arrow icon or under the "File" menu).
3.  Select **"Compile to HTML"**.
4.  Save the resulting file as `index.html`.

### Method B: Using the Standard Download

If you are using the manual method (Notepad++/VS Code):

1.  Locate the file `compile.html` in your main ChoiceScript folder.
2.  Open it in your web browser.
3.  Click **"Browse"** and locate your `startup.txt`.
4.  The tool will automatically find all other scenes listed in your `*scene_list`.
5.  Click **"Compile"**.
6.  It will generate a file. Save this as `index.html`.

---

## 2. Option A: Hosting on Itch.io (Recommended)

[Itch.io](https://itch.io) is the standard platform for indie text games. It is free and handles the technical side perfectly.

1.  **Create an Account:** Go to Itch.io and sign up.
2.  **Create a Project:** Click "Upload New Project."
3.  **Title:** Enter your game name.
4.  **Kind of Project:** Select **HTML** (You have a ZIP or HTML file to be played in the browser).
5.  **Upload:**
    -   Take your compiled `index.html` file.
    -   Right-click it and **Compress/Zip** it so it is inside a `.zip` file (e.g., `game.zip`).
    -   Upload that zip file to Itch.io.
6.  **Embed Options:**
    -   Check **"This file will be played in the browser"**.
    -   **Viewport Dimensions:** Standard ChoiceScript size is usually around **800 x 600**, or check "Mobile Friendly."
7.  **Save and View:** Click "Save & View Page." You can now send the link to anyone.

---

## 3. Option B: Hosting on Dashingdon (Community Favorite)

[Dashingdon](https://dashingdon.com) is a free hosting site built _specifically_ for ChoiceScript. It is widely used for beta testing and Works-In-Progress (WIPs).

_Note: You do **not** compile your game for Dashingdon. You upload the text files._

1.  **Create an Account:** Sign up at Dashingdon.
2.  **Create Game:** Click "New Game."
3.  **Upload Files:**
    -   Upload your `startup.txt`.
    -   Upload your `choicescript_stats.txt`.
    -   Upload all your scene files (`chapter_one.txt`, etc.).
    -   _Do not upload the `web` folder or index.html; Dashingdon provides the engine._
4.  **Play:** Dashingdon generates a link immediately. This is the fastest way to share a game for testing.

---

## 4. Option C: GitHub Pages (Free & Professional)

If you are tech-savvy and want a professional link (e.g., `yourname.github.io/game`), use GitHub.

1.  **Create a Repository:** Name it something like `my-text-adventure`.
2.  **Upload:** Upload your compiled `index.html` file to the repository.
3.  **Settings:**
    -   Go to the repository **Settings**.
    -   Scroll down to **Pages** (on the left sidebar).
    -   Under **Source**, select `main` (or `master`) branch.
4.  **Wait:** In about 2 minutes, GitHub will give you a live link to your game.

---

## 5. Option D: Your Own Website (WordPress/Squarespace)

If you have a personal blog, you cannot simply upload the HTML file to your media library, as most CMS platforms (like WordPress) will try to download the file rather than play it.

**The Solution: The iFrame**

1.  Upload your compiled `index.html` to a file host (like GitHub Pages or Itch.io) first.
2.  On your personal website, create a code block and paste this:
    ```html
    <iframe
        src="LINK_TO_YOUR_GAME_ON_ITCH_OR_GITHUB"
        width="800"
        height="600"
        frameborder="0"></iframe>
    ```
3.  This embeds the game window directly onto your blog post.

---

## Summary Checklist Before Deploying

Before you upload, do one final "Pre-Flight Check":

-   [ ] **Did you run Quicktest?** Ensure there are no game-breaking bugs.
-   [ ] **Are all images included?** If you use `*image`, the image files must be zipped up _with_ the HTML file (for Itch.io) or hosted online (for Dashingdon).
-   [ ] **Is the title correct?** Check the `*title` command in `startup.txt`.
-   [ ] **Did you remove debug commands?** Make sure you didn't leave a `*set strength 1000` or a debug skip menu active in the game code.
