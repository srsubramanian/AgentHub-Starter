# Build: "How TLS Keeps a PAN Private" — animated, step-by-step explainer page

## Goal and audience
Build ONE self-contained HTML page, published as an artifact, that teaches an engineering manager in a regulated fintech (PCI DSS v4.0.1) how TLS protects a card number (PAN) in a "PAN research UI": analysts reveal full PANs in a CAT 1 viewer iframe embedded in a CAT 3 portal, with the reveal API and vault inside the CDE on AWS. Teach one concept at a time, slowly and in detail, and finish with the whole system on one screen. Use the test card 4111 1111 1111 1111. No real data.

## Tech constraints
- One HTML file with inline CSS and JS. Hand-authored inline SVG diagrams; no diagram libraries, no images.
- Animation library: Motion (motion.dev), UMD build pinned: `https://cdn.jsdelivr.net/npm/motion@11.18.2/dist/motion.js` (global `Motion`). Use `Motion.animate(from, to, {duration, ease, onUpdate})` for value tweens, `Motion.inView` for autoplay, and `Motion.frame.update(cb, true)` / `Motion.cancelFrame(cb)` for the live loop. Include a small requestAnimationFrame fallback if Motion fails to load.
- Fonts from Google Fonts: IBM Plex Sans (body), IBM Plex Sans Condensed (headings), IBM Plex Mono (PANs, ciphertext, code).
- Respect `prefers-reduced-motion`: no autoplay, no live loop, and every diagram still shows its finished state.
- **Complete at rest:** every scene renders its END state on load, so the page reads fully before anything moves. Play rebuilds the SVG and animates to that same end state. (Implement this by running each scene's play() in an "instant" mode on load, where every tween jumps to its final value.)

## Visual design
- Cool slate neutrals, light and dark themes via CSS tokens (`:root`, `@media (prefers-color-scheme: dark)` guarded by `:root:not([data-theme="light"])`, and `:root[data-theme="dark"]`).
- Semantic colors, used consistently everywhere:
  - **Blue (accent):** sealed with the browser's TLS key (key A / key 1)
  - **Purple (accent2):** sealed with a second, internal TLS key (key B / key 2)
  - **Red (danger):** readable / clear PAN or request
  - **Green (ok):** protection worked / allowed
  - **PCI zones:** CAT 1 = pink fill + rose stroke; CAT 2 = pale yellow + ochre; CAT 3 = pale green + green; Public = light grey. Zones are drawn as dashed rounded bands behind nodes, with an uppercase label at the bottom-left.
- Scene cards: white surface, 1px border, 14px radius, a mono number badge ("01", "0A", "09B", "LIVE"), a condensed h2, and a muted lede.
- Under each diagram: a two-column area with numbered "beats" on the left (an ordered list; the active beat highlights in accent-bg while playing) and a "Takeaway" box on the right (accent left border, accent-bg).
- Reusable SVG vocabulary: rounded node boxes (title + subtitle); wires; "packets" (rounded rect, mono text, small padlock icon shown when sealed; kinds: clear, cipher, cipher2, bad (dashed red), cert (green outline), neutral, none); eye icon for eavesdroppers; chips; key pills ("key 1", "key 2"); a thick rose "wall" line for the same-origin boundary.

## Page structure
1. **Header:** eyebrow "PAN research UI · PCI DSS v4.0.1 · TLS explained", h1 "How TLS keeps a PAN private, one idea at a time", and an intro telling readers to start with the live view, then the basics, then the scenes. Optionally link a companion Whiteboard.
2. **Sticky bar:** chips linking to #live, #s0a, #s0b, #s1…#s9, #s9b, #s10, #s11; a Speed select (0.5×, 0.75× default, 1×, 1.5×); and a "Pause after each step" checkbox. Step mode makes Play stop before each beat until the scene's "Next step" button is pressed.
3. **Each scene's controls:** Play (becomes "Replay"), Next step (enabled only while paused), and a live status line. Replay cancels any running animation for that scene.
4. **Autoplay:** each scene plays once when ~60% visible (not scene 10, and not with reduced motion).
5. **Footer:** a note that diagrams are simplified (TLS 1.3 combines the handshake steps), that 4111… is a test number, and "confirm scope decisions with your QSA".

## LIVE — "The whole system, running" (top of main)
A continuously animated flow map, inspired by OpenRouter's routing graphic (dots moving along SVG paths in a frame loop, writing positions directly to SVG attributes).
- **Layout (viewBox 1010×390):**
  - Bands: Endpoint (CAT 1), Public, CAT 2, CAT 1 · CDE.
  - Left: three "Viewer iframe" nodes (analyst A/B/C).
  - Then tall lane boxes (title at top, empty lower half): Wi‑Fi / ISP, Shared edge, CDE ALB, Reveal API, Vault.
  - Two tracks run through the lower half of every box: requests on the top track, responses on the bottom. Bezier curves fan in from each viewer and back out.
  - Draw the dots ABOVE the boxes so they visibly pass through them.
- **Dots:** each dot is one reveal, spawned about 1.9/s, max ~44. It goes viewer → vault on the request track and back on the response track, at ~150 px/s × speed. It carries a fake reference ID and test PAN for the tickers.
- **Segmented control "Where TLS ends":** No TLS / TLS ends at the shared edge / TLS ends in the CDE (default).
  - Dot colour: red everywhere with no TLS. Otherwise blue up to the ALB, purple inside the CDE, and red only on the last curve into the viewer (the PAN is displayed there).
  - Each mode has a set of "reader" boxes: none = Wi‑Fi, edge, ALB, API, vault; edge = edge, ALB, API, vault; cde = ALB, API, vault. Readers show a "reads PAN" tag and flash a red halo each time a dot passes.
  - With no TLS, the Public band turns red ("Public · reads PAN"). With TLS ending at the edge, the CAT 2 band turns red ("Now CAT 1"). Node subtitles update to match.
- **"Inject tampered packets":** dashed red dots enter at Wi‑Fi. They're dropped with an expanding burst ring at the first TLS terminator (the edge in edge mode, the ALB in cde mode). With no TLS they reach the API and count as "got through".
- **"Pause traffic"** button.
- **Stat tiles below the map:**
  - Reveals completed
  - PAN readable outside CAT 1: "Nowhere" (green) / "Shared edge + its logs" / "Wi‑Fi, ISP, shared edge" (red)
  - Tampered packets (N dropped · N got through)
  - Wi‑Fi eavesdropper captures (a live mono ticker)
  - Shared-edge admin can read (a live ticker)
  - Tickers update when a dot crosses that node: random hex ciphertext normally, or "reveal REF1077" / "PAN 6011 …" in red when that box can read.
- Run the loop only while the map is ≥15% visible, the tab is visible and the view isn't paused. Seed ~20 dots so the first frame is full. Add a legend.

## 0A — "What TLS is: an envelope inside an envelope"
- **Left:** nested layers.
  - Outer IP/TCP envelope with the label "readable by every router" and the header line `52.4.18.9:443 → 203.0.113.7:51544 · 1,284 bytes`.
  - Inside it, the TLS record (blue fill, padlock, "TLS record: encrypted + sealed", "tamper seal · 8c1f 02ab").
  - Inside that, the HTTP response, in red mono: `HTTP/1.1 200 OK`, `Cache-Control: no-store`, `Set-Cookie: session=7Hq2xV9cLm`, `{ "pan": "4111 1111 1111 1111" }`.
- **Right:** "What a network observer sees" (eye icon).
  - Can see: IP addresses and ports; hostname, from the handshake; size and timing of traffic.
  - Cannot see (green): URL path and headers; cookies and session tokens; the PAN in the body.
  - Three chips: Confidentiality, Integrity, Authentication. They light green as each is earned.
- **Beats:**
  1. The response starts as plain HTTP.
  2. TLS seals it: the lines scramble into deterministic hex; confidentiality and integrity light up.
  3. The IP/TCP envelope wraps it.
  4. The observer panel appears.
  5. Authentication lights up (point to scenes 03–04).

## 0B — "Where TLS ends, and what 'continues' really means"
- **Lane:** Viewer iframe → Wi‑Fi / ISP → front door → CDE ALB → Reveal API.
- Each TLS connection is a translucent tunnel bar behind the nodes, labelled "connection 1 · key A" (blue), "connection 2 · key B" (purple), and so on.
- Forwarder boxes are semi-transparent so the tunnel shows through them; tag them "forwards bytes · no key".
- Tunnel ends are tagged "decrypts · can read" in red. The viewer is tagged "creates and reads".
- A "Readers" list at the right fills in as boxes decrypt, ending with "N readers".
- **Toggle "Front door":**
  - NLB passthrough (default): 2 tunnels, 3 readers.
  - Shared CloudFront: it terminates TLS, so 3 tunnels and 4 readers, with CloudFront in red.
- **Animation:** a packet locks with key A, passes the forwarders, unlocks (turns red) at each tunnel end, then re-locks with a new key and continues.
- **Beats:** tunnel between exactly two machines; forwarders hold no key; the tunnel end decrypts ("TLS ends here"); a brand-new tunnel with its own handshake and key (re-encrypting protects the next wire, not the box that decrypted); count the readers.
- **Takeaway:** "Where does TLS end?" = "which is the first box that needs to read HTTP?" CloudFront, ALB and API Gateway always terminate TLS; an NLB with a TCP listener doesn't.

## Scenes 01–11 (and 09B)
**01 — The problem: a card number has to travel.** Lane: Analyst browser, Wi‑Fi / ISP, Shared network, Reveal API (dashed red, "no TLS (bad)"). A clear "PAN 4111…" packet travels right to left; eye icons pop at the shared network and Wi‑Fi with "reads 4111 1111 1111 1111". Takeaway: every box that can read a PAN is in scope.

**02 — Encryption: a lock and a key.**
- Row 1: Plaintext → "Encrypt with key K" → "Ciphertext + tag" (the PAN scrambles to `9f3a 77c1 0be4 52d9`); a "tag 3fa7 c09e · tamper seal" chip appears.
- Row 2: ciphertext → "Decrypt with key K" → PAN ✓.
- Row 3: "Decrypt with wrong key" (dashed red) → "✗ tag check fails: rejected".
- Takeaway: encryption moves the secret to the key.

**03 — Certificates: proving the server is real.**
- Nodes: Certificate Authority (top, dashed "signs the certificate" arrow to the ALB), Analyst browser, CDE ALB ("holds private key (ACM)"), and an Impostor server (dashed red, "copied cert, no key").
- A ClientHello packet goes to the ALB; a green cert card returns.
- A checklist ticks: Signed by a trusted CA; Name is pan.cde.company.com; Not expired or revoked; Proves it holds the private key.
- The impostor's card turns red: "✗ proof fails: browser refuses to connect".

**04 — Agreeing a secret key in public (ECDHE as paint mixing).**
- Columns: Browser / Eavesdropper on the network / CDE ALB. Rows: public, secret, mixture, result.
- A yellow public paint is copied to both sides. Each side has a secret colour (red / blue, "secret, never sent"). Each makes a mixture.
- The mixtures cross the middle, where ghost copies stay and the label reads "sees both mixtures". They land on the opposite side and tween to the same final colour (average of all three): "session key ✓" / "same key ✓".
- The eavesdropper's combination is a different colour: "✗ wrong colour: can't un-mix".
- Takeaway mentions that the server signs its half with the cert key, and explains forward secrecy.

**05 — The sealed request crosses the network.** Lane: browser, Wi‑Fi / ISP, Shared edge (CAT 2, "NLB, TCP passthrough"), CDE ALB (CAT 1). The request locks to ciphertext, and hop labels read "sees: ciphertext + hostname" and "sees: ciphertext only". A second packet has one character flipped at the edge ("flips a bit"), turns dashed red, and is dropped at the ALB ("✗ tag check fails: dropped").

**06 — TLS termination: where the lock opens.**
- Bands: Public, CAT 2, CAT 1 · CDE account.
- Toggle: "Do: terminate in the CDE" vs "Avoid: terminate at a shared edge".
  - Do: the packet unlocks at the ALB ("decrypts here") and the CAT 1 band brightens ("readable only here").
  - Avoid: it unlocks at the edge, the edge node turns dashed red ("+ logs, config, admins"), and the CAT 2 band becomes "Now CAT 1".
- Takeaway: the first place PAN is readable is where CAT 1 starts.

**07 — Inside the CDE: re-encrypt, check, detokenize.** All inside a CAT 1 band: CDE ALB → Reveal API task → Vault, with "key 2" pills. A purple-sealed request goes to the API and unlocks; checks appear ("✓ entitled role", "✓ MFA step-up passed", "✓ case reason given"). A token packet `tok_8XK2Q` goes to the vault and the PAN comes back; "clear PAN in memory only" appears.

**08 — The PAN comes home.**
- A mini "PAN viewer (CAT 1 iframe)" box at the top shows `•••• •••• •••• 1111`.
- The PAN is sealed with key 2 to the ALB, swapped onto key 1 ("clear for a moment, in CAT 1"), and crosses the edge and Wi‑Fi as ciphertext.
- It unlocks in the viewer. The display unmasks to the full PAN, a countdown bar shrinks, and it re-masks.

**09 — Why the viewer is an iframe.** Two panels side by side.
- **Without an iframe:** a CAT 3 page holds chips (Page JS renders the PAN, Session replay, Analytics / RUM, Other micro-frontends). The PAN lands in the page and every chip turns red: "all of this is now in PCI scope".
- **With an iframe:** the PAN lands only in a pink "CAT 1 viewer" box behind a vertical same-origin wall. Probes from the chips hit the wall with ✗: "parent page stays CAT 3".
- Takeaway: a small dedicated UI can simply be all CAT 1; the iframe pays off inside a big shared portal.

**09B — Inside the browser: how the same-origin wall works.**
- **Browser window:** a top bar showing `https://research.company.com/case/123`.
- **Left:** the CAT 3 parent page DOM in mono (whitespace preserved): `<body>`, `<div id=case>Case 123 · card ending 1111</div>`, `<script src=session-replay.js>`, `<script src=analytics.js>`, `<script src=portal-app.js>`, `<iframe src="https://pan.cde…/view?txn=REF123">`, `</body>`.
- **Right:** the CAT 1 viewer DOM, with `<span id=pan>4111 1111 1111 1111</span>` in red.
- A wall between them with a "≠ origin" badge. During play the iframe line highlights with the note "↑ the parent sees this tag and its src, nothing inside".
- **Probes** travel from the scripts to the wall, turn red, and log to a "Parent page console" below:
  - `iframe.contentDocument` → null
  - `iframe.contentWindow.document` → ✗ SecurityError
  - `replay: new MutationObserver(document)` → records an empty iframe box
  - `fetch("https://pan.cde…/reveal")` → ✗ blocked by CORS, and no viewer session token
  - Finally a green `postMessage({type:"revealed"})` travels from the viewer to the parent: "status only, never the PAN".
- **Takeaway list:**
  - Use a separate registrable domain (e.g. company-cde.com), because browsers isolate processes per site and SameSite treats subdomains as the same site.
  - Use `__Host-` host-only cookies, never set `document.domain`, and put only an opaque reference in the iframe URL.
  - Send `frame-ancestors` naming only the research origin, and check `event.origin`.
  - The wall doesn't stop extensions, endpoint malware, screenshots or a fake overlay from a compromised parent, which is why some QSAs treat the parent as CAT 2.

**10 — Where a bad actor could sit (interactive, no Play).**
- Lane: Analyst machine (endpoint, CAT 1), TLS proxy (dashed, "corporate, if any"), Wi‑Fi / ISP, Shared edge, CDE ALB, Reveal API.
- Small "!" markers above each position. Buttons select a position; the selected marker turns red, a "what they get" packet scrambles in under it, and a detail panel shows Gets (as a pill), Why and Control.
- Positions:
  - Malware on the analyst's machine: what's on screen; harden the endpoint or use VDI.
  - Corporate TLS-inspection proxy: clear PAN; exclude the CDE domain from inspection.
  - Public Wi‑Fi / ISP: ciphertext + hostname; TLS 1.2+ (Req 4.2.1).
  - Fake server: nothing; keep the private key in the CDE and don't install unknown root CAs.
  - Shared network admin: ciphertext only; keep it in passthrough so it stays CAT 2.
  - Someone with ALB access, the cert key or WAF body logs: clear PAN; CDE account, MFA, audit, no body logging.

**11 — Everything together.**
- Bands: Endpoint, Public, CAT 2, CAT 1 · CDE. A dashed green "CAT 3 page" outline around the viewer iframe node, with a masked PAN above it.
- Six beats:
  1. Cert travels from ALB to browser, then key-1 pills appear.
  2. Sealed request crosses Wi‑Fi and the edge.
  3. ALB unlocks, then re-seals with key 2 to the API.
  4. Checks "entitled ✓ MFA ✓ reason ✓"; token to the vault; PAN back.
  5. PAN returns sealed on both legs.
  6. Viewer unmasks and re-masks; "page can't read it".
- "Remember" box: encrypt every hop · terminate TLS only inside the CDE · keep the cert key in CAT 1 · re-encrypt behind the ALB · check before detokenizing · show PAN only in a CAT 1 viewer · harden the endpoint or use VDI.
- Colour legend. Link back to #live.

## Writing style
Short, plain sentences from the reader's side. Name real AWS components (ALB, NLB TCP listener, CloudFront, ACM, WAF, ECS/Fargate) and PCI requirements where relevant (3.4.1, 3.4.2, 4.2.1, 8.2.8, Req 7/8/10). No emoji. Diagram labels are 1–4 words; explanations go in beats and takeaways.

## Quality bar
Before publishing, render once in a headless browser (each scene at rest, plus all three Live modes with tampering on). Fix overlapping labels, check there are no console errors, then publish.
