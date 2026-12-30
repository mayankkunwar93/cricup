<p align="center">
  <img src="assets/cricup-thumbnail.jpg" alt="CricUp" width="720">
</p>

<h1 align="center">CricUp</h1>

<p align="center">
  Cricket's board game. Sign cricketers, build partnerships and collect match fees from your rivals.<br>
  One HTML file. No build step, no server, no dependencies to install.
</p>

<p align="center">
  <a href="#play-it">Play</a> ·
  <a href="#how-the-game-works">How it works</a> ·
  <a href="#put-it-on-your-own-site">Put it on your site</a> ·
  <a href="#editing-the-game">Editing</a>
</p>

---

## Play it

- **Hosted:** https://YOUR-USERNAME.github.io/cricup/
- **Offline:** download `index.html` and open it in any browser.

## Screenshots

| Board | Match in progress |
| --- | --- |
| ![Board](docs/screenshot-board.jpg) | ![Match](docs/screenshot-match.jpg) |

| Player card | On a phone |
| --- | --- |
| ![Player card](docs/screenshot-card.jpg) | ![Phone](docs/screenshot-phone.jpg) |

## How the game works

Roll the dice and move around the ground. Land on an unsigned cricketer to sign him, or send him to auction for everyone to bid on. When a rival lands on one of your players, they pay you a match fee.

- **Partnerships.** Two cricketers from one country double the fee (Fifty Partnership). The whole country triples it (Century Partnership).
- **Upgrades.** Own every player from a country and you can upgrade them through five levels, up to 55 times the base fee.
- **Tournaments and sponsors.** Tournaments pay more the more you own. TV Rights and the Kit Deal charge by the dice roll.
- **The Pavilion.** Run Out! sends you there. Get out by rolling doubles, paying the fee, or using a free card. Three doubles in a row also sends you there.
- **Trades.** Offer players, cash and cards to anyone, at any time. Counter-offers included.
- **Debt.** Below zero, nothing is sold for you. Downgrade, mortgage or sell, or give up.
- **Winning.** The match runs until one player is left, or until the overs run out in a T20 or ODI match.

## Features

- **Play on one device** with up to 6 players, human or computer, on easy, normal or hard.
- **Play online** with friends: create a room, share the link, and everyone joins from their own phone. Rooms run peer-to-peer over a public MQTT broker, so there is nothing to host.
- **Voice chat** in online matches, straight between players' devices over WebRTC.
- **Chat and stickers**, some with recorded voice lines.
- **Two boards**: Classic legends and Women's stars, with the squad drawn fresh each match.
- **Match rules you can switch on or off**: partnership bonus, Rain Delay jackpot, auction, no fees from the Pavilion, mortgage, even upgrades and random batting order.
- **Turn timer** that plays a simple move for anyone who runs out of time.
- **Light and dark themes**, board zoom, full screen, and a layout that reflows for phones held either way.
- **Saved matches** on this device, and a shareable result image.
- Reconnects an online player who drops out, and the computer covers them while they are away.

## Put it on your own site

### GitHub Pages

1. Push this repository to GitHub.
2. Settings → Pages → Build and deployment → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Your game is live at `https://YOUR-USERNAME.github.io/cricup/` within a minute or two.

### Blogger, WordPress or any CMS

Open `src/cricup-embed.html`, copy all of it, and paste it into a post or page in **HTML view**. It is self-contained: styles, artwork and sound are inside the file, and everything is scoped to `#cricup`, so it will not disturb the rest of your theme.

### Any web host

Upload `index.html`. That is the whole site.

## Editing the game

Everything lives in one file, in this order:

| Part | What it holds |
| --- | --- |
| `<style>` | All the styling, scoped to `#cricup`. Themes, board layout, phone and landscape layouts. |
| `SP` | The 44 board squares, in order, with prices. |
| `TEAMS`, `FLAGS` | Countries, their colours and their flag artwork. |
| `MAPS`, `EXTRA`, `TOP` | The cricketers each board can draw from. |
| `FREE`, `DRS` | The Free Hit and DRS Review cards. |
| `RULES` | The rules the host can switch on or off. |
| `SFX`, `STK` | Sound effects made in the browser, and the stickers. |
| Game flow | `newGame`, `doRoll`, `land`, `nextTurn`, `endGame`. |
| Online | `hostCreate`, `guestJoin`, `hostData`, `guestData`. |
| Rendering | `render` and the `render*` functions it calls. |

To add a cricketer, add a line to the right country in `EXTRA`. To change a price, edit that square in `SP`.

### Optional: your own recordings

Sticker voice lines fall back to the device's own speech. To use real recordings instead, host your audio and set them before the game script runs:

```html
<script>window.CRICUP_STICKER_AUDIO = ['https://example.com/six.mp3', 'https://example.com/four.mp3'];</script>
```

### Optional: a TURN server for voice chat

Voice chat uses public STUN servers, which is enough for most networks. On strict networks, add your own TURN server:

```html
<script>window.CRICUP_TURN = [{ urls: 'turn:example.com:3478', username: 'user', credential: 'pass' }];</script>
```

## Privacy

No accounts, no tracking, no analytics. Saved matches and settings stay in your own browser. Online matches pass game state through a public MQTT broker and nothing is stored there; voice audio goes directly between players' devices.

## Browser support

Any current version of Chrome, Edge, Firefox or Safari, on desktop or mobile. Online rooms and voice chat need a connection that allows WebSockets and WebRTC.

## What is in this repository

| Path | What it is |
| --- | --- |
| `index.html` | The whole game as a web page. This is what GitHub Pages serves. |
| `src/cricup-embed.html` | The same game without the page wrapper, to paste into Blogger. |
| `assets/` | The thumbnail used for link previews. |
| `docs/` | Screenshots and the publishing guide. |

## Contributing

Issues and pull requests are welcome. Please keep it to one file, with no build step and no runtime dependencies beyond the MQTT client the game loads only when you open an online room.

## Licence

MIT. See [LICENSE](LICENSE).

Cricketers' names are used for identification only. This is an unofficial fan project, not connected with any board, league or player.
