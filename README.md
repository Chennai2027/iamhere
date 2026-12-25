# I AM HERE – first prototype

## Included files
- `index.html` – the app
- `manifest.webmanifest` – home-screen installation metadata
- `sw.js` – basic offline caching for supported browsers

## Publish free using GitHub Pages
1. Sign in to GitHub and create a new **public** repository named `iamhere`.
2. Upload all three files to the repository's main/root folder.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The address will look like:
   `https://YOUR-USERNAME.github.io/iamhere/`
7. Open that HTTPS address on your phone.

## Add to phone home screen
- iPhone: open the link in Safari → Share → Add to Home Screen.
- Android: open the link in Chrome → menu → Install app / Add to Home screen.

## Important limitations
- No GPS, account, database, mobile data, or server is used by the beacon itself.
- The friend needs to know the chosen colour pair in advance. The friend does not need this app just to identify the screen.
- Screen Wake Lock works only in supported browsers and normally requires HTTPS. iPhone browser support varies; if the screen dims or locks, adjust Auto-Lock temporarily in Settings.
- A web page cannot reliably force maximum screen brightness. Set brightness manually.
- iPhone Safari may limit true fullscreen mode; the colour display still works.
- Test in a safe, open area first. Sunlight, viewing angle, phone brightness, and crowd density affect visibility.
- This is a visual beacon, not a locator. It cannot tell your friend your distance or direction.

## Suggested first field test
Try it with two phones in a moderately crowded, open place. Agree on a colour pair beforehand, keep the beacon phone above head height, and check whether the pattern can be spotted from different angles and distances. Do not use rapid flashing.
