# PET PANIC! (web version)

A browser version of PET PANIC!, a pet shop game. Feed, wash, groom and play with the pets before their owners come back, and earn each shift's goal to keep the shop open.

It is one file, `index.html`, with no build step. It works with a keyboard, or with on-screen buttons on phones and tablets.

## Play it locally

Open `index.html` in any web browser.

## Put it online with Render

1. Sign in at [render.com](https://render.com) (signing in with GitHub is easiest).
2. Click **New +** → **Blueprint**, pick this repository, and click **Apply**. Render reads `render.yaml` and creates a free static site.
3. When it finishes, your game is at the `onrender.com` address Render shows, for example `https://pet-panic.onrender.com`.

Each time you push a change to this repository, Render puts the new version online automatically.

Instead of a Blueprint you can also click **New +** → **Static Site**, pick this repository, leave **Build Command** empty, and set **Publish Directory** to `.`.

## Controls

| Key | Action |
|---|---|
| **W A S D** or **arrow keys** | Move |
| **E** | Pick up from a station, or use your item on a nearby pet |
| **Space** | Drop your item |
| **Enter** | Start a shift (or start over after game over) |
| **1**, **2**, **3** | Buy an upgrade between shifts |
| **Esc** | Pause |
| **M** | Music on or off |
| **F** | Fullscreen |

On a touch screen, use the arrow pad on the left, **E** and **DROP** on the right, and tap the game to start or resume.
