# Getting CricUp onto GitHub

Two ways. Pick whichever you prefer: the first needs no software installed.

## 1. In the browser, no tools

1. Go to https://github.com/new
2. Repository name: `cricup`. Description: "Cricket's board game, in one HTML file." Choose **Public**. Leave "Add a README" unticked, because this folder already has one.
3. Click **Create repository**.
4. On the empty repository page, click **uploading an existing file**.
5. Drag in every file and folder from this bundle: `index.html`, `README.md`, `LICENSE`, `.gitignore`, `.editorconfig`, and the `assets`, `docs`, `src` and `.github` folders.
6. Commit message: "First commit". Click **Commit changes**.

To turn on the website: **Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save**. A minute later your game is at `https://YOUR-USERNAME.github.io/cricup/`.

Then edit the first link in `README.md` to point at that address.

## 2. From the command line

```bash
cd cricup

git init
git add .
git commit -m "First commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/cricup.git
git push -u origin main
```

Then turn on Pages as described above.

## Changing the game later

```bash
# edit index.html
git add index.html
git commit -m "Say what changed"
git push
```

GitHub Pages republishes by itself, usually within a minute. Hold Shift and reload if your browser shows the old version.

## Keeping the Blogger copy in step

`src/cricup-embed.html` is the same game without the surrounding page, ready to paste into Blogger's HTML view. After changing `index.html`, copy everything between (and including) the `<link>` tag and the final `</script>` into `src/cricup-embed.html` so the two do not drift apart.

## A tidy repository

- One commit per change, with a message that says what changed.
- Tag releases if you want: `git tag v1.0 && git push --tags`.
- Add topics on the repository page (`game`, `cricket`, `board-game`, `javascript`, `html5`) so people can find it.
