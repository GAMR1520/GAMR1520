---
week: 6
title: Publishing your game
---

Once your game works, you can put it online so that other people can play it by opening a link.
They won't need to download your code or install anything.
A link is also a good way to show your work in a portfolio.
This page covers two free ways to publish a plain HTML, canvas and JavaScript game: [GitHub Pages](#github-pages) and [itch.io](#itchio).
You can choose either one, or use both.

> Publishing is optional.
> It does not replace your JavaScript assignment submission: you still need to submit your code and a six-minute video through Learning Zone.

## Prepare your game

Put everything your game needs into one folder.
Your starting page must be named `index.html` and sit at the top level of that folder, for example:

```plaintext
my-game/
    index.html
    style.css
    scripts.js
    thing.js
    images/
        player.png
    sounds/
        jump.mp3
```

Before you upload anything, check the following:

- **Use relative paths only.** Write `images/player.png` or `./images/player.png`.
  Don't use a path on your own computer, such as `C:\Users\...`, or a path that starts with `/`, such as `/images/player.png`.
  A leading `/` looks for the file at the top of the whole website, rather than in your game's folder.
  Use forward slashes (`/`), not backslashes.
- **Match capital letters exactly.** If the file is `images/player.png`, then `images/Player.png` won't work online.
  Web servers treat upper and lower case as different, even if your own computer doesn't.
  Using only lower case letters and avoiding spaces in filenames makes this easier.
- **Test with Live Server.** Open your game folder in VSCode and run the game using [Live Server]({{"references/live-server" | relative_url}}).
  Play through it and check that the images and sounds load.
- **Credit your assets.** If you used images, sounds, fonts or code made by someone else, check that its licence allows you to share it.
  Credit the creators on your game's page or in a `README.md` file.
- **Leave out anything private.** Only upload the files the game needs.
  Don't upload personal information, passwords or other private files.

## GitHub Pages

GitHub Pages publishes the files in a GitHub repository as a website.

### Create an account and a repository

1. If you don't already have an account, [sign up for GitHub](https://github.com/signup) and verify your email address.
2. Sign in, then select the *+* icon in the upper-right corner and click *New repository*.
3. In the *Owner* dropdown, select your own account.
   Give the repository a simple name, such as `my-game`. This name will become part of your game's web address.
4. Choose a public repository.
   On a free GitHub account, GitHub Pages requires the repository to be public, so anyone will be able to see your code as well as play your game.
5. If you are going to upload your files through the website, turn on *Add README*.
   If you are going to use Git instead, read the [optional Git instructions](#optional-uploading-with-git-or-vscode) first.
6. Click *Create repository*.

> As a student, you can also apply for the [GitHub Student Developer Pack](https://education.github.com/pack), which includes free GitHub Pro while you are a student.

### Upload your files through the website

1. Open the main page of your new repository.
2. Above the list of files, open the *Add file* dropdown and click *Upload files*.
3. On your computer, open your game folder.
   Select everything inside it, including any folders such as `images` and `sounds`, and drag it all onto the GitHub page.
   You can also use *choose your files*.
   Upload the contents of the folder, not the folder itself, so that `index.html` ends up at the top level of the repository.
4. Type a short description in *Commit message*, such as *Add game files*.
   A commit is a saved set of changes to your repository.
5. Choose to commit to the current branch (`main`), then confirm the commit.
6. Go back to the main page of the repository and check that `index.html` is listed there and that your subfolders contain the right files.

Uploads through the website are limited to 25 MiB per file and 100 files at a time.
If you need more than that, use Git.

### Turn on GitHub Pages

1. In your repository, click *Settings*.
   If you can't see it, look under the additional menu beside the repository tabs.
2. In the sidebar, under *Code, planning, and automation*, click *Pages*.
3. Under *Build and deployment*, find *Source* and select *Deploy from a branch*.
4. In the branch dropdown, select `main` (or whichever branch your repository uses as its default).
5. In the folder dropdown, select the root folder, `/`.
6. Click *Save*.
7. Wait a minute or two.
   Sometimes it takes up to 10 minutes.
   Refresh the *Pages* settings page and, when the site is ready, click *Visit site*.

Your game's address will look like this:

```plaintext
https://<username>.github.io/<repo>/
```

For example, if your username is `alex` and your repository is `my-game`, the address is `https://alex.github.io/my-game/`.

### Update your published game

To update a game that you uploaded through the website, repeat the upload steps with the new or changed files.
Use the same filenames and upload each file to the same folder as before, so that it replaces the old version.
For a file inside a subfolder, open that folder in the repository first and upload the file there.
If you renamed or removed a file on your computer, delete the old file from GitHub as well.
GitHub republishes the site automatically whenever you commit changes to the published branch, and the address stays the same.

### Optional: uploading with Git or VSCode

If you are comfortable with Git, you can push your game from your computer, which makes later updates quicker.
Git needs to be installed and set up, as described in GitHub's guide to [adding locally hosted code to GitHub](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github).

For a game that isn't already in a Git repository, create the GitHub repository as above but **don't** add a README, licence or gitignore file.
Then open a terminal in your game folder and run:

```console
git init -b main
git add .
git commit -m "Add game files"
git remote add origin REMOTE-URL
git push -u origin main
```

Replace `REMOTE-URL` with the address of your repository, which you can copy from its setup page on GitHub.
`git add .` adds everything in the folder, so check first that the folder contains only what you want to publish.
If Git asks you to sign in, follow its prompts or the [authentication instructions](https://docs.github.com/en/authentication).

After that, publish later changes with:

```console
git add .
git commit -m "Update game"
git push
```

You can also use VSCode to work with GitHub: see [VSCode and GitHub](https://code.visualstudio.com/docs/sourcecontrol/github).
Pick one way of updating your repository.
If you upload some changes through the website and push other changes with Git, the two copies can get out of step.

## itch.io

itch.io is a website for sharing games.
It can run your game directly on its own page, where you can add a description, screenshots and controls for players.

### Make a ZIP file

Put your game files into a single ZIP file.
Zip the **contents** of your game folder, not the folder itself, so that opening the ZIP shows `index.html` straight away:

```plaintext
my-game.zip
    index.html
    scripts.js
    images/
        player.png
```

First, open your game folder and select all the files and subfolders you need inside it.
Leave out hidden folders such as `.git`.

- **Windows:** right-click one of the selected items and choose *Show more options -> Send to -> Compressed (zipped) folder*, as described in [Microsoft's instructions](https://support.microsoft.com/en-us/windows/zip-and-unzip-files-f6dde0a7-0fec-8294-e1d3-703ed85e7ebc).

- **macOS:** in Finder, Control-click one of the selected items and choose *Compress*.
  macOS calls a ZIP made from several items *Archive.zip*.

Rename the ZIP to something like `my-game.zip`, keeping the `.zip` extension.
Double-click it to check that `index.html` is at the top level.
itch.io only accepts ZIP archives for HTML games; other archive types such as `.rar` or `.7z` won't work.
If your whole game is a single HTML file with no separate files, you can upload that file directly.

### Create your game page

1. [Register a free itch.io account](https://itch.io/register), or log in if you already have one.
2. Click *Dashboard* in the top bar, then select *Create new game*.
   You can also go straight to the [new project page](https://itch.io/game/new).
3. Give your game a title and a short description.
   Add a longer description explaining the controls, and include your asset credits.
4. Set the kind of project to HTML (*HTML*, or *HTML Game* under *Kind Of Game*), so that itch.io runs your game in the browser.
5. If you want the game to be completely free, choose *No payments* in the pricing options.
6. Upload your ZIP file.
   Make sure it is marked as the file to play in the browser: if there is a *This file will be played in the browser* checkbox beside it, tick it.
7. Once the file has uploaded, an *Embed options* section appears.
   Choose *Embed in page* and enter the width and height of the viewport, which is the area of the page where your game runs.
   Use the same size as your canvas.
   For example, for `<canvas id="canvas" width="600" height="600"></canvas>`, enter 600 for both.
   If your page shows other things around the canvas, such as a score or buttons, make the viewport large enough to include them.
   You can also add a *Fullscreen Button*.
8. Under *Visibility & access*, leave the page as *Draft* while you test it.
   Click *Save & view page*.
   The first time you open the page, itch.io may take a moment to process the ZIP.
9. Play the game on itch.io and check that everything works.
   If you want a few other people to try it first, edit the page and change the visibility to *Restricted*, which lets you give access to selected people or set a password.
10. When you are ready, edit the page, set the visibility to *Public* and save.
    Copy the address of your game's page to share it.

A normal course project will easily fit within itch.io's [HTML game limits](https://itch.io/docs/creators/html5#zip-file-requirements).
After extraction, a game can have no more than 1,000 files and 500MB in total, and no single file can be larger than 200MB.
Each file's path and name can be up to 240 characters long.
itch.io also limits upload sizes on new accounts, and allows up to 10 uploaded files per page, so remove old versions when you update.

### Update your itch.io game

Make a new ZIP file, edit your project page and upload it.
Test the new version, then delete the old ZIP file and save.

## Which should I choose?

| | GitHub Pages | itch.io |
| --- | --- | --- |
| Best for | Students already using GitHub, and anyone who wants to show their code | Sharing a game with players and showing games in a portfolio |
| What visitors see | Just your game | Your game on a page with a description, screenshots and credits |
| Sharing your code | Your code is publicly visible on a free account | Other players don't automatically get access to your source repository, although browsers still download the game's files |
| Updating | Push or upload your changed files | Upload a new ZIP and delete the old one |

## Common problems

**The page is blank.**
Open the browser developer tools (press *F12*, or right-click the page and choose *Inspect*) and select the *Console* tab.
Reload the page and look for errors in red.
The first error is often the cause of the others.
The *Network* tab shows which files the browser tried to load and which ones failed.

**A script or image fails with a 404 error ("not found").**
The browser couldn't find the file.
On itch.io, a missing file may show a 403 error instead.
Check that you uploaded the file, that the path is relative, and that every capital letter matches.
JavaScript files imported as modules need the file extension, for example `./thing.js`.
A relative path inside a module's `import` is relative to the file containing that import.
Assets loaded by your HTML or JavaScript, such as images, are normally relative to the HTML page.
Also check that you didn't upload the outer game folder by mistake, putting `index.html` one level too deep.

**The whole GitHub Pages site shows 404.**
Wait up to 10 minutes and try again.
Then check *Settings -> Pages*, make sure you chose the right branch and folder, and check the address you are using.

**I still see the old version of my game.**
GitHub may not have finished publishing your update.
Reload the page with *Ctrl + Shift + R* (or *Cmd + Shift + R* on a Mac) to load a fresh copy instead of one stored by your browser.

**There is no sound.**
Browsers usually block audio until the player interacts with the page.
Start your music or sound effects when the player clicks a start button or presses a key.
On itch.io, suggest that players click the game first so that it responds to keyboard controls.
If there is still no sound, check the console for a missing audio file.

**The game doesn't work when I double-click `index.html`.**
Opening the file directly gives an address starting with `file://`.
Browsers block JavaScript modules (`<script type="module">`) loaded this way.
Use [Live Server]({{"references/live-server" | relative_url}}) to test locally, and share your published link rather than sending people the files.
