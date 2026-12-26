# Afterglow

A 2026 reflection game for friends sitting together. Everyone sees the same question on their phone. All answers stay in the room.

## Hosting

Upload **only `index.html`** to a static HTTPS host and open its URL. There is no build step, account, API key or database to set up. The HTML includes the game, questions, two illustrations, fonts and MQTT.js 5.10.4. Bundling the client avoids a third-party script request from an in-app browser.

The host must serve the file as HTML and allow its inline scripts, styles, embedded images and fonts. Live play needs internet access and outbound secure WebSocket connections to at least one broker that everyone can reach. A local file URL won't give friends a usable link.

## Playing

1. Enter your first name, tap **Create game** and keep that tab open. Wait for **Live**.
2. Tap **Copy invite link** and send the link to your group. You can also tap the code to copy it. Friends can open the link or use **Join** with the code or link. If the browser blocks copying, select and copy the text shown.
3. Check the player list before tapping **Start round**. At least two players must be connected. Matching names get numbers in join order.
4. Each connected player draws a different question. The owner reads theirs aloud. Go round the circle so everyone can answer or say “pass”. Only the owner can tap **Done** once everyone has had a turn. A tick marks each finished question.
5. Someone joining mid-round can answer aloud straight away. They'll draw their first question next round. After the last question, anyone can tap **New round**.

The 60 original questions are shuffled as a bag. Every slip comes out once before the bag is refilled. If it runs out partway through a round, slips already drawn in that round stay in the new bag for later.

## Sync and recovery

- A random 16-character code (80 random bits) goes in the URL fragment. Each room uses the MQTT topic prefix `afterglow/2026/v1/<code>/`.
- The preferred broker is `wss://broker.emqx.io:8084/mqtt`. The fallback is `wss://broker.hivemq.com:8884/mqtt`. Clients automatically try the other broker after a connection failure or missing host heartbeat. The two brokers are independent. Guests look for a live host, and the host republishes its latest snapshot on reconnect.
- The host processes requests in order. It publishes a versioned, retained snapshot on `state` at QoS 1. Guests validate incoming state and ignore old versions. Requests on `request` carry the player ID and, for turn actions, the round and index. A pending action is retried until the turn changes. A replay can't advance a later question.
- Five-second check-ins and host messages on `pulse` track presence. After about 22 seconds without a check-in, a player is marked away and left out of future draws until they return. Current assignments stay fixed.
- Each browser saves its room identity in local storage. The host also saves the latest snapshot. History state provides a fallback for a same-tab refresh when storage is blocked. Open the same link in the same browser to resume. Keep one tab per player. A different browser or cleared storage can create a new identity.
- If the host sleeps or closes the page, bring the original tab back or reopen the link in that browser. If the question owner loses connection, wait for them to reconnect. Losing the host's saved state or an assigned owner's identity can require creating a fresh game.
- If a browser keeps reconnecting, check the code, host tab and network. A messaging app may suspend background tabs or block WebSockets. Try a regular browser or a different network before starting. Large text, long names and large groups may require scrolling. Each game has room for 60 identities.

## Privacy

Use first names and share the link privately with trusted friends. These are public brokers with no account or access controls. The code makes accidental discovery unlikely. Anyone monitoring topics could read or alter messages, and brokers may retain snapshots after play. The game sends names, random IDs, presence and game state including question numbers. It has no answer field, microphone access or analytics. Leaving keeps the browser's saved identity so you can rejoin.

## Verification

Run `node test.mjs` with Node.js 20 or newer. No package installation is needed. Tests extract the rules directly from the HTML.

- **8 passed, 0 failed** on Node.js 24.22.1. Coverage includes the question pool, invite codes, duplicate names, host and owner rules, stale updates, late arrivals, new rounds, refill boundaries over 100 rounds and malformed snapshots.
- Served the HTML locally and tested three isolated Chromium sessions with the embedded MQTT.js client. Browser WebSocket connections were redirected to local Aedes MQTT brokers. Verified retained updates, link copying, joining by link and code, duplicate names, mid-round entry, a guest refresh with local storage blocked, host refresh, completion, a guest starting the next round and reconnecting. A separate two-broker run verified fallback with the primary unavailable to the host.
- Inspected mobile screenshots of setup and play. With six sample players all 60 questions fit without page scrolling at 320 × 568, 360 × 640, 375 × 667, 393 × 740, 390 × 844, 414 × 896, 430 × 932, 1280 × 720 and 1440 × 900.
- The workspace proxy blocked direct WebSocket tunnels to the public brokers. Public-network delivery and the native WhatsApp, Messenger and Instagram webviews remain unverified.

## Assets

Fraunces and DM Sans are embedded under the SIL Open Font License. MQTT.js uses the MIT licence. Licence text is included in the HTML.

<details>
<summary>Illustration prompts</summary>

The built-in image generation tool created both backgrounds. They are embedded as WebP data in the `--wide` and `--tall` properties in `index.html`.

**Landscape**

Full bleed, landscape 3:2 illustration. Australian beach at sunset, a breezy joyful contemporary vintage travel poster painted with gouache on grainy paper. No writing or typography anywhere. A wide ocean vista seen from a hillside of wildflowers. Make a stunning, chic, simple and graphic hand-painted image with confident slightly imperfect brush edges and subtle dry brush paper grain, rich luminous pastel colours. No outline. 
Composition very important: upper TWO THIRDS is big open sky, a gorgeous pale, clear, powder sky blue at top fading through pale yellow into apricot and watermelon pink near the low horizon. Huge empty sky in the centre for later overlay. A few long, wispy salmon pink and warm ivory cumulus cloud streaks coming in from left and right edges, and just 3 tiny hand-painted dark blue gulls off to the right against the sky. At x=22% from LEFT, a large glowing disc of buttery light yellow sun low in the orange pink sky, meeting the ocean. Ocean horizon at 70% down. A golden trail of shimmering reflected light below the sun on a turquoise, cornflower and cobalt blue ocean with some short cream flecks of light. Distant hazy periwinkle headlands at far left and right. A tiny elegant sailboat with ivory sails well over to the right, at x=80%. Framing ONLY THE LOWER CORNERS in foreground are stylish loose deep blue and dark teal leafy bushes with expressive bright yellow and pink cosmos wildflowers, bottom centre stays open water. Use flattened shapes and beautiful colour blocking with tactile analogue screenprint texture, fresh and lighthearted, like high-end art stationery. No people, no buildings, no text, no borders, no UI, no lettering.

**Portrait**, using the landscape as the reference

Create a new tall PORTRAIT 9:16 phone wallpaper version of this Australian seaside gouache illustration. Keep the same charming vintage screenprint style, paper grain texture, colours, clouds, flowers and everything else. Recompose for tall phone format: the top TWO THIRDS is light powder blue to light apricot open sky with just a few pink wispy clouds coming in a little from the edges and three small blue gulls high up at the top right. Keep the middle of the sky empty. Move the horizon very low down to 81% down the image, so ALL the scenery is in the bottom quarter. A round pale yellow sun at x=27%, y=76%, meets the water, pink orange horizon with a tapered golden trail of reflected sunlight, blue ocean, a small ivory sailboat on the right, dusky distant headlands, dark blue and turquoise leafy foreground with bright pink and yellow cosmos flowers in LOWER CORNERS ONLY framing the water. No lettering, text, no UI, no borders. Full bleed.

</details>
