# MusicBlast

MusicBlast is a static website for a fictional open-air electronic music festival in Bengaluru, India. Visitors can watch the festival trailer, check the countdown, and try a demo pass registration from start to finish.

**Festival date** · Saturday, 17 April 2027  
**Gates open** · 6:00 PM IST (UTC+05:30)

## Features

- **Responsive festival landing page.** Find the event details and jump directly to the trailer or pass registration from the main navigation.
- **Live countdown.** See the days, hours, minutes, and seconds until gates open. The countdown uses the device clock and displays a status message when it reaches zero.
- **Captioned trailer.** Play the bundled MP4 using the browser’s video controls. English captions are available through the video player.
- **Demo pass registration.** Enter a name and email address and choose **General admission** or **Front stage**. The form shows errors beside invalid fields and focuses the first field that needs attention.
- **Dedicated confirmation page.** A successful submission shows the guest’s name, pass type, event details, and a generated `MB-` reference code. Opening the page without a registration in the current session shows a link back to the form.
- **Accessibility features.** The site provides a skip link, visible keyboard focus, labeled inputs, and styles that respect the browser’s reduced-motion preference.

## Tech stack

The site uses HTML, CSS, and vanilla JavaScript. It can run on any static web server with a modern browser and JavaScript enabled. There are no package installs, build steps, API keys, or backend services.

## Run locally

1. Download or clone the repository, or extract `MusicBlast_Source.zip` if you have the source archive.
2. In VS Code, open the folder that directly contains `index.html`, `styles.css`, and `app.js`.
3. Open **Terminal → New Terminal** and start a local server. Use the command that matches your operating system.

   **macOS or Linux**

   ```sh
   python3 -m http.server 8080 --bind 127.0.0.1
   ```

   **Windows with the Python launcher**

   ```powershell
   py -3 -m http.server 8080 --bind 127.0.0.1
   ```

4. Keep the terminal running and open [http://127.0.0.1:8080](http://127.0.0.1:8080) in your browser. Press **Ctrl+C** in the terminal to stop the server.

If the **Live Server** extension is already installed in VS Code, open `index.html`, click **Go Live**, and use the URL it opens. Serve the project over HTTP so the browser can load the caption track and use session storage consistently.

## Try the demo

1. Open **Trailer**, press **Play**, and enable English captions in the video controls.
2. Check that the countdown updates and shows the time remaining until the scheduled opening.
3. Open **Get a pass** and submit the empty form to see the validation messages.
4. Enter **Alex Rao** and **alex@example.com**, choose either pass, and select **Register**.
5. On the confirmation page, check the guest name, pass type, and reference. Refresh in the same tab to see that the confirmation persists for that session.

### Registration and storage

Use sample details. The browser validates the email and discards it. It saves the guest’s name, pass type, and reference in `sessionStorage` for the current tab and site origin. Submitting again in the same tab replaces that tab’s previous demo registration. The form does not send emails, process payments, or issue real tickets.

## Project structure

| Path | Purpose |
| --- | --- |
| [`index.html`](index.html) | Landing page, countdown markup, trailer, and registration form |
| [`confirmation.html`](confirmation.html) | Confirmation details and fallback link to registration |
| [`styles.css`](styles.css) | Shared layout, responsive styling, and reduced-motion rules |
| [`app.js`](app.js) | Countdown, form validation, session storage, and confirmation rendering |
| [`assets/festival-hero.jpg`](assets/festival-hero.jpg) | Festival artwork |
| [`assets/musicblast-trailer.mp4`](assets/musicblast-trailer.mp4) | Bundled trailer |
| [`assets/trailer-poster.jpg`](assets/trailer-poster.jpg) | Video poster image |
| [`assets/captions.vtt`](assets/captions.vtt) | English WebVTT caption track |
| `.nojekyll` | Marker for serving the project as static files on GitHub Pages |

## Publish on GitHub Pages

Keep `index.html`, `confirmation.html`, `styles.css`, `app.js`, `.nojekyll`, and the `assets/` directory together at the repository root. Use that root as the publishing source. The site uses relative paths, so the assets and confirmation page can load under the repository’s GitHub Pages URL.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Browser shows `ERR_CONNECTION_REFUSED` | Start the local server, keep its terminal open, and use the same host and port printed by the server. |
| Port `8080` is already in use | Run the same command with `8000` and open [http://127.0.0.1:8000](http://127.0.0.1:8000). |
| Browser shows a directory listing | Open or serve the folder that directly contains `index.html`. |
| Trailer or captions are missing | Keep the complete `assets/` folder in place, serve the site over HTTP, and enable English captions in the player. |
| Register is disabled or confirmation is missing | Enable JavaScript and browser storage, then submit the form again from the same local site and tab. |
