# Bring the Cats Home

A classroom game about statistical prediction. Students fly over an ASCII-art farm, write a rule set that guesses which animals are cats from noisy scanner readings, and accept or reject each match. Every cat brought home sits in the **Home basket**. Every wrong animal lands in the **Oops basket** and stays for 3 days.

The whole game is one file, `index.html`. It needs no build step and no server code.

## Put it on GitHub Pages

1. Create a new public repository on GitHub, for example `bring-the-cats-home`.
2. Upload `index.html` and this `README.md` to the repository's main branch.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and the `/ (root)` folder. Save.
4. After a minute or two, the game is live at `https://<your-username>.github.io/bring-the-cats-home/`.

## Notes

- **Fonts:** JetBrains Mono and Hanken Grotesk load from Google Fonts. If they can't load, the game falls back to the browser's own monospace font.
- **Saved rule sets:** each browser remembers its last applied rule set. Nothing is sent to a server, and groups don't share data.
- **Copy scan log:** copying to the clipboard needs HTTPS, which GitHub Pages provides.
- **Same farm for every group:** share the world code shown in **Settings**. Each group types it into **Play code** so everyone plays the same farm.
- **Performance:** if the game runs slowly on school laptops, lower **Detail** or **View distance** in **Settings**.
- **Motion sickness:** **Comfort flying** is on by default (turn it off in **Settings** for faster flight). The plane flies slowly at a steady height, hovers at each stop, the camera stops rotating, and the plane and terrain characters stop flickering.
- **Accessibility:** **Settings** → **Look** includes **Paper**, a black-and-white version with terrain outlines and bold black animal dots on an off-white background. Settings also has high contrast, colour-blind labels, larger text, reduce motion (also follows the device setting), a text list of nearby animals with Scan buttons, and keyboard keys for every camera control. Game messages are announced to screen readers.
