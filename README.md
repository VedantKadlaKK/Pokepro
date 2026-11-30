# PokéPro official website

A static marketing website with local artwork, feature showcases, searchable/copyable commands, seasonal event guide, community and legal pages. No dependencies, bot tokens, database, tracking scripts or live account connection. The UI examples and countdown are illustrative/schedule-based, not bot telemetry.

## Configure before publishing
- In `config.js`, set `installUrl` to the exact current Discord Developer Portal install URL and `communityInvite` to your verified permanent community invite. The default install link points to application 1575193544661139477; without a public community invite the community button opens the server for existing members only.
- Fill in all placeholders in `contact.html`: legal operator name, real support email (also update mailto), permanent community URL, host/processing regions, log/backup retention. Remove its setup notice after review. Confirm actual data deletion, encryption at rest, access controls and backup retention. Review the terms and privacy policy and replace their proposed effective date with the actual effective date. Update the privacy hosting paragraph to identify the chosen host. These are drafts; obtain legal review as appropriate. Do not submit verification until the contact and privacy practices are accurate.
- Website artwork originates from supplied PokéPro assets and cached Pokémon imagery. Confirm permission to publicly distribute all artwork and third-party IP before publishing. The project disclaimer is not an IP license.
- All gameplay commands should be tested on the running bot. Profile and quest screenshots are sample previews, not real-time stats. No website login, shop, live Pokédex or backend is included.

## Deploy using Vercel (recommended)
1. Create a GitHub repository (or reuse pokepro-legal), upload all extracted files and folders to its root, commit to main. Never upload the game source, .env, database or bot token.
2. Open https://vercel.com/new, connect GitHub, import the repository.
3. Framework preset Other, root directory repository root, no build command, output directory `.`. Included vercel.json provides static settings. No environment variables.
4. Deploy, open the actual assigned URL, check Home, Commands, Events, Terms, Privacy and Support. Use the actual deployed URL plus `/terms.html` and `/privacy.html` for Discord Developer Portal verification.
5. Future commits to the production branch trigger redeployment. Use a custom domain if desired. Check Vercel plan eligibility for the project's use.

## GitHub Pages alternative
Settings > Pages > Deploy from a branch > main > /(root) > Save. Use the published repository URL. Relative internal links work under a repository subpath. Vercel configuration is not used by GitHub Pages.

## Local preview
Open index.html, or run `python -m http.server 8080` in the extracted folder and visit http://localhost:8080. Copy buttons work best on HTTPS or localhost.

## Yellow theme and screenshot replacement
The default theme is yellow (#FFD633) and charcoal; winter retains ice blue. All showcase files go in `assets/showcase/`. Replace `logo.png`, `battle-hero.png`, `catching.png`, `battle.png`, `profile.png`, and `winter-event.png` with your own PNGs using the same filenames. The bundled battle and catching pictures are illustrative composites of existing game assets; profile/event are sample previews. Update the hero caption in index.html when replacing it with a real screenshot. Keep logo square, and preserve the natural aspect ratio of screenshots.
Optional files: `marketplace.png`, `breeding.png`, `quests.png`, `auction.png`, `trading.png`, `pokedex.png`. Upload them into the same folder and add their exact filenames to the `showcaseImages` array in config.js, e.g. `["marketplace.png", "auction.png"]`. These panels appear when the images load. No optional panels display with missing files. Crop/redact personal data and verify publication rights before uploading.
