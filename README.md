# Suncoast Turbo

A browser-based arcade racing game built with React, Vite, and Canvas. The same game works on PC and mobile. Scores are stored in the player's browser; they are not shared between devices or domains.

## Download The Correct Upload

The ZIP containing the entire source project cannot be uploaded directly. It contains TypeScript and a Wrangler configuration. Cloudflare's drag-and-drop uploader only accepts already-built files.

1. Open the game preview and click **Cloudflare ZIP** at the top of the start screen.
2. The browser downloads `UPLOAD-THIS-TO-CLOUDFLARE.zip`. Upload that file in Cloudflare Pages using **Drag and drop your files**.
3. Do not upload the original project ZIP, the project folder, or the root `index.html`.

If Cloudflare still reports TypeScript or Wrangler files, select the exact ZIP you tried in the upload guide's **Check your ZIP** control. It shows which files Cloudflare is likely finding; the check is local and does not upload your file. A custom soundtrack is included automatically in the upload ZIP.

If you cannot open the preview, extract the original project ZIP and open `DOWNLOAD-CLOUDFLARE-ZIP.html` in a browser. Click its download button and upload the resulting `UPLOAD-THIS-TO-CLOUDFLARE.zip`. This helper works offline and does not need Node or Wrangler. You can also drag the extracted `cloudflare-pages` folder into Cloudflare instead.

The upload ZIP contains only the built `index.html`, with no TypeScript or Wrangler files. The same game works on PC and mobile. After editing the source, run `npm run build` to update the download button's source, the offline helper, the clean ZIP, and the `cloudflare-pages` folder.

## Music

Suncoast Turbo has an original, synthesized soundtrack that loops while racing. It is silent on the title screen, pauses when you pause or leave the tab, resumes when you race again, and respects the global mute button. Use **Music** in the pause menu to toggle it separately.

The music timeline is scheduled with the Web Audio API and loops seamlessly. If the page is hidden, the game pauses and the loop stops instead of playing over the title screen.

### Add your own licensed recording

1. Create `public/music/` in the project.
2. Add exactly one of these files: `suncoast.mp3`, `suncoast.ogg`, `suncoast.m4a`, or `theme.mp3`.
3. Run `npm run build`.
4. Play the new preview. The game detects the audio file automatically, loops it during races, pauses it with the game, and includes it in the generated Cloudflare upload ZIP.

Keep the file under 20 MB and only use audio you have permission to distribute. Copyrighted recordings, including commercial album tracks such as "Flower in a Hurricane", cannot be bundled without a license from the rights holders. Without a custom file the original synth soundtrack is used.

## Controls

- Desktop: use A/D or the left/right arrow keys to steer, down arrow to brake, Space to boost, and P to pause. `M` mutes all audio; music can also be toggled in the pause menu.
- Phone: tap or slide on the left steering pad, use Drift and Turbo on the right, and tap Pause at the top. The game automatically accelerates.
- Tablet: the same on-screen steering, Drift, and Turbo controls are shown in portrait and landscape, sized for thumb use and kept clear of the speedometer.
- If a device is not detected as touch-capable, open the pause menu and turn **Touch controls** on manually. The choice is saved locally.

## Run locally

Use Node.js 22.19.0 or newer. The included `.nvmrc` also selects a compatible version for Cloudflare Pages.

```sh
nvm install
nvm use
npm ci
npm run dev
```

## Other Cloudflare Deployment Options

The Pages project name and static output directory are configured in `wrangler.jsonc`. Change `suncoast-turbo` to your own Pages project name if it is already taken or you are deploying to an existing project.

### Deploy with Wrangler

After installing dependencies, log in and create the project once. Skip the project creation command if it already exists.

```sh
npx wrangler login
npx wrangler pages project create suncoast-turbo --production-branch main
npm run pages:deploy -- --branch main
```

Use the same name in the project creation command and `wrangler.jsonc`. Replace `main` with your project's production branch if it differs. For a preview deployment, use a different branch name:

```sh
npm run pages:deploy -- --branch my-preview
```

To test the production build locally with the Pages runtime, run `npm run pages:dev` and open the URL printed by Wrangler.

### Deploy from Git

For Git integration, connect the repository to a Cloudflare Pages project and select the React (Vite) preset:

- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: repository root

The name in `wrangler.jsonc` must match the Pages project. Cloudflare reads `.nvmrc` to select Node.js. Production and preview deployments follow the branch settings of the Pages project.

Direct Upload and Git integration are separate project types in Cloudflare Pages.

## Browser tests

```sh
npx playwright install chromium
npm run test:e2e
npm run test:upload
```

On Linux, Playwright may also require `npx playwright install-deps chromium`.