# avatar-coco-love.github.io

Home page with links to all my projects: https://avatar-coco-love.github.io/

Contact on the page is an X link (@_cody_clements); no phone number.

- `index.html`: the page (one card per project; no build step).
- `share.jpg`: link-preview image (1200×630 JPEG, ~110 KB) for when the page is
  shared: "My projects" over a 3×2 grid of the six games' card frames. Keep it
  under 300 KB (WhatsApp and some other apps drop bigger preview images), and
  give it a new file name when it changes so apps don't show a cached old one.
- `img/*.webp`: card images (800×420, WebP, 5–35 KB each), each a real frame
  from the game, taken with Playwright from the game's own repo served locally:
  Lumen Core mid-fight with The Triad (Surge), Gloamdeep at dusk with the lantern
  lit, Foldwork's first floor, Watershed's map after a few years, TacticalRPG
  mid-battle in round 2 (`?seed=7&auto=1`, HUD hidden, zoomed in), Worldtender's
  free build with two Random bases, zoomed in (HUD hidden), Project Deity's
  planet from the default seed at the starting view. Emergent Arcade
  and Animal Mail Route use their own share images, served from their sites
  (owner's choice).
- `qr.png`: QR code for the page's address. It never changes, so adding a
  project is just a new card in `index.html`.

Card order (owner's choice): [Lumen Core](https://avatar-coco-love.github.io/ClaudeGame/),
[Gloamdeep](https://avatar-coco-love.github.io/gloamdeep/),
[Emergent Arcade](https://avatar-coco-love.github.io/emergent-arcade/),
[Foldwork](https://avatar-coco-love.github.io/foldwork/),
[Animal Mail Route](https://avatar-coco-love.github.io/animal-mail-route/),
[Watershed](https://avatar-coco-love.github.io/watershed/),
[TacticalRPG](https://avatar-coco-love.github.io/TacticalRPG/) (working title),
[Worldtender](https://avatar-coco-love.github.io/Worldtender/),
then [Project Deity](https://avatar-coco-love.github.io/project-deity/) (working title).
Nexus Drift is off the page for now.

`email-list/Code.gs`: the Apps Script behind the "Get updates" form. It lives
in the Google Sheet "Email list (projects page)" (Extensions > Apps Script) and
is deployed as a web app (Execute as: Me, Who has access: Anyone). A copy is
kept here so it isn't lost; editing this file does nothing until it's pasted
into Apps Script and redeployed.
