# Forge 937

Forge 937 is a design and development studio. It creates logos, profile pictures, and custom websites, and builds its own apps and sites.

This is a public showcase of that work. The products here are not for sale yet. If you would like to test any of them, please email forge937@tutamail.com.

Each website, and the studio, also has its own app.

## KryptX

<img src="images/kryptx.jpg" alt="KryptX malware scanner" width="320">

KryptX is an all-in-one Android security suite, built to work with KryptX Browser as the most secure browser-and-suite combo we could design. A VPN, a crypto wallet, a firewall, a vault, and a malware scanner live in one app, with a phone-hardening audit that scores the device from 0-100. It is post-quantum ready. Data on the phone is locked behind strong, layered encryption. Network traffic is encrypted and verified end to end, keys stay in the phone's secure hardware, and every release is hardened so it is tamper-proof and resists reverse engineering.

### The suite

The first thing you see is a **phone security score from 0-100**, drawn from a lockdown audit of how the device is actually set up. Weak spots pull the number down. Each fix you make, with a button that takes you to the right setting, pushes it up. The goal is simple: keep hardening the phone until that score is at the top.

| Layer | What KryptX applies | Why it matters |
| --- | --- | --- |
| At rest | Strong, layered encryption over the vault, wallet, settings, and related stores | A copied file stays locked and unreadable |
| In transit | Encrypted, verified connections and a private VPN tunnel | Stops snooping, fake servers, and quiet downgrades |
| Keys | Hardware-backed key storage, unlocked by biometrics or device PIN | Secrets are not sitting in a plain file |
| Runtime | A locked-down, sandboxed app | Limits what other apps can reach |
| Release | Proprietary release hardening | The shipped app is tamper-proof and resists reverse engineering |

- **Phone security score (0-100).** This is the guided path to a fully secured phone. It rates the lockdown audit as a single number you can watch rise, so you always know where you stand and what to do next.
- **Encryption at rest and in transit.** Stores on the phone, including the vault and wallet, are protected by multiple layers of strong encryption. When the VPN is on, traffic moves through an encrypted tunnel, and the app's own connections are verified so they cannot be impersonated. If someone copies the files off the phone, or watches the network, they should meet a locked door.
- **Keys stay on the phone, in hardware.** Sensitive keys are generated and kept in the phone's secure hardware, and only work after a real fingerprint, face, or PIN unlock.
- **App lock.** A secure lock screen over KryptX itself, with a PIN or biometrics, that guards everything inside the app (the wallet, the vault, the logs, all of it) if someone picks up the phone.
- **VPN.** A full-tunnel encrypted VPN. While it is connected, you can send all traffic through the tunnel so nothing quietly splits off and leaks. If the tunnel drops, KryptX does not cut off the whole internet by itself. You can use the phone's built-in VPN lock settings when you want that extra hold. The firewall, encrypted DNS, and intrusion alerts can still run with the VPN off. Post-quantum protection is part of the suite as well.
- **Firewall.** You decide what gets through. Run it beside the VPN, or on its own. When you want everything stopped, one control shuts it down.
- **Private DNS.** Lookups can go through encrypted, filtered DNS, so the names you resolve are not left in the clear. KryptX also warns if another DNS setting would weaken that protection.
- **Port and probe protection.** KryptX watches for scans and repeated probes against the phone and can block the source.
- **Vault.** A locked place for files you choose to store, encrypted and opened only after an unlock. It protects what you put in KryptX, not the entire phone storage.
- **Malware scanner and antivirus.** Check what is on the phone, catch threats, and isolate what should not be there in a virus vault. When something looks wrong, KryptX can walk you to the fix.
- **Intrusion detection.** Clear alerts when something tries to get in (a blocked connection, a probe, a suspicious move), with the chance to allow or block it.
- **Cell tower security.** Watches the cell you are on for signs of a fake tower or IMSI-catcher, and for a sudden drop onto a weaker, poorly encrypted network. It warns you. It cannot block the tower itself.
- **Wi-Fi safety.** Checks the network you joined and can warn about open or outdated Wi-Fi and look-alike "evil twin" access points.
- **Cache cleaner.** One control to clear app caches across the phone, freeing space and leftover data without touching logins.
- **Kill apps.** Shut down apps that are still running in the background.
- **Junk sweep.** A cleanup pass for leftover junk beside the cache cleaner.
- **File shredder.** Secure delete for files you choose, so a normal delete is not the last word.
- **Location lockdown.** Tighten or cut off location access so apps and the network are not quietly following the phone.
- **Bloatware tools.** Help removing or steering you through leftover manufacturer apps you do not need.
- **Anti-tamper and release hardening.** Every release goes through proprietary hardening, and a modified or repackaged copy of the app is refused. The code on the phone is secured against reverse engineering, not just the features around it.

### The wallet

The wallet is non-custodial. The recovery phrase is created and kept on the phone. KryptX never sees it, cannot recover it, and has no buy, trade, or exchange feature. It lives on a screen that blocks screenshots, behind the same hardware-backed keys as the rest of the suite, and it is built so a careless paste or a look-alike address does not empty an account. You can create a 12- or 24-word phrase, or restore from a phrase or from an encrypted backup file you chose a place for. A screen lock on the device is required to open the wallet.

Every send waits for your approval. Receive by QR or address, keep stablecoins and other tokens alongside your coins, and review your history, all inside the same protected wallet.

| Capability | What you get |
| --- | --- |
| Networks | Bitcoin, Litecoin, Dogecoin, Ethereum, plus mesh for moving value when a normal connection is not available. Tested on each, including mesh |
| Key storage | Hardware-backed, with biometric or PIN unlock |
| Backup | Password-protected encrypted backup of the phrase to a location you pick. Older backup versions still restore. KryptX will never ask you to type your words into a website or a "support" form |
| Fees | Economy, Normal, and Fast / priority (the default), so you can pay for speed when you need the next blocks |
| Send / receive | Review and confirm before a send, QR for receive, optional send-all, and mesh or offline send for coins when a live connection is not available (token transfers need a live connection) |
| Screen privacy | Wallet screens stay private, including a block on screenshots |

- **Your recovery phrase is locked down.** It is encrypted and held under a hardware-backed key, and it only opens with your fingerprint, face, or device PIN when you need it. You are not leaving the keys to the kingdom in a notes file.
- **Secure, encrypted transactions.** Sends are approved by you, signed on the phone, and handled under the same strong encryption as the rest of the suite. The wallet checks that a send matches what you approved.
- **Backup and recovery.** Write the words down and keep them offline. KryptX cannot get them back for you. Or save an encrypted, password-protected backup file to a place you pick, and restore from that file or from the phrase later. A popup or site that asks you to type your words to "back up" or "sync" them is not KryptX.
- **Fee handling.** Pick Economy, Normal, or Fast / priority before you send. Fast is the default when you want the next blocks. Economy is there when you can wait.
- **Tokens, carefully.** USDC and USDT are built in, and you can add other tokens. The wallet is built so a token send stays a simple send, not the kind of approval a drainer wants.
- **Tested on every network it supports, including mesh.** Bitcoin, Litecoin, Dogecoin, and Ethereum are in the wallet. Mesh is there for moving value when a normal connection is not. Token transfers need a live connection. The source tests cover each of those, including mesh.
- **Anti-scam checks before you send.** KryptX checks that an address is real for the coin you picked. It catches look-alike and hidden-character tricks, and it is built so a careless paste or a fake payment link does not empty an account. Before a large typo becomes a permanent mistake, the wallet can stop an amount that cannot exist.
- **Locks and biometrics.** The suite app lock, the device screen lock, and biometric or PIN protection all sit in front of signing and phrase access.

## KryptX Browser

<img src="images/kryptx-browser.jpg" alt="KryptX Browser start page" width="320">

KryptX Browser is a private Android browser from the same studio, built to work with the KryptX suite as the most secure browser-and-suite combo we could design. It is a full browser, private by default, hardened the same proprietary way as KryptX, and it refuses a tampered copy of itself. Every release is built to be tamper-proof and to resist reverse engineering. Encrypted DNS, HTTPS enforcement, script and tracker blocking, fingerprint protection, and cookie controls are first-class features, not optional afterthoughts.

| Control | Default posture |
| --- | --- |
| Transport | HTTPS-only, with a warning and an explicit choice if a site is still on HTTP |
| DNS | Encrypted DNS, including when you want that path even with the KryptX VPN on |
| Scripts | Per-site shield: allow, block, or trust |
| Trackers / ads | Blocking on, with optional tighter filters when you want them |
| Cookies | Third-party cookies blocked, privacy signals sent, cookie banners can be rejected |
| Fingerprinting | Protections on (you can turn them off per site) |
| WebRTC | Kept from exposing your address |
| Session | Tab close and exit wipe session data. One-tap Burn clears everything |
| Lock | Optional app lock (biometrics or device PIN) and optional screenshot blocking |

- **HTTPS enforcement.** You are taken to a secure connection. If a site is still on plain HTTP, you get a warning and a clear choice, not a silent downgrade that leaves the page open to tampering.
- **Script blocking.** A shield lets you allow, block, or trust scripts per site. A page does not get to run whatever it wants just because you opened a link.
- **Tracker and ad blocking.** Trackers and ads are stopped as you browse, so more of the web is not quietly profiling you.
- **Optional content blocking.** A stronger blocker is there when you want tighter filters on top of the built-in protection.
- **Fingerprint protection.** The browser limits the small signals sites use to tell phones apart, so you are harder to follow from site to site.
- **Cookie controls.** Third-party cookies are blocked, privacy signals are sent, and cookie banners can be rejected for you. Other sites do not get a free pass to follow you around.
- **Encrypted DNS.** Lookups are encrypted, including when you want that even with the KryptX VPN on, so the names of the sites you visit are not left in the clear.
- **WebRTC leak protection.** Pages are kept from quietly exposing your address while they are open.
- **Private by default.** Closing a tab or leaving the app wipes that session's browsing data. One-tap Burn clears everything and starts clean.
- **Site permissions.** Camera, microphone, location, and similar access are asked per site and stay under your control, instead of being granted once and forgotten.
- **Referrer controls.** The browser limits what the next site can learn about where you came from.
- **A real browser.** Tabs, a search-capable address bar, bookmarks, downloads, find-in-page, reader view, a QR scanner, and a desktop-site option are all built in. It is meant to work alongside the rest of the KryptX suite, so protection and browsing are one story, not two apps that ignore each other.

## The live studio

<img src="images/jed43-studio.jpg" alt="The live studio's 3D room, with an avatar walking the stage" width="320">

<img src="images/studio-red-room.jpg" alt="Song arranger with tracks" width="200">
<img src="images/studio-mixer.jpg" alt="Mixer" width="200">
<img src="images/studio-piano.jpg" alt="Piano with step sequencer" width="200">
<img src="images/studio-analog-synth.jpg" alt="Semi-modular analog synth" width="200">
<img src="images/studio-violin.jpg" alt="Violin and strings" width="200">

The live studio is its own product inside jed43.com: a full music studio in the browser, not a skin over a generic DAW. It is password-gated. You get instruments, a drum kit, tracks, a mixer, recording, and export, plus a 3D room you walk with an avatar, in first or third person, with high graphics when the device can take it. Friends can jam together in a session and save their work. AI help is built in. Coming soon: virtual reality and augmented reality support.

| Surface | What it is |
| --- | --- |
| Arranger | Multi-track song view, clips, and arrangement |
| Mixer | Channel levels, routing, and a mix you can actually finish |
| Instruments | Piano and step sequencer, semi-modular analog synth, violin and strings, drum kit, and more |
| 3D room | A walkable stage, avatar movement, first- and third-person views |
| Session | Password-gated access, shared jam, saved work |
| Front end | Shipped studio code is hardened for release, so it resists tampering and reverse engineering |

## Grok Vision

<img src="images/grok-vision-senses.jpg" alt="Grok Vision in action: the 3D room, what Grok sees with distance labels on each instrument, a top-down map, and what it hears" width="720">

<img src="images/grok-vision-view1.jpg" alt="Grok Vision video rendering: piano and arp frames over a heat spectrogram, 20s build-up in D minor at 129 BPM" width="480">

Grok Vision gives Grok eyes, ears, and a voice in the live studio's 3D room. It sees what's around the avatar in both first and third person, walks the room, and knows where every instrument is and how far away each one is. It detects movement and sound, listens without changing the mix, picks up the mood or emotion of the music, and talks with you. It can show a heat-style view of the sound and a live view of the space. Grok can play live, compose chords, notes, and entire songs, and mix and master a song live on the studio's mixer board, then send back an MP3. It can also render videos with visuals, like the instrument frames and spectrogram above. Coming soon: playing video games, including mapping a USB controller. The concept already works for emulated games on a website.

| Sense | What Grok gets |
| --- | --- |
| Vision | First- and third-person views, labeled objects in sight, distance and direction, a top-down map, and a closer look when needed |
| Hearing | A listen-only view of the mix and instruments, a spectrogram, pitch, level, beat and key, and a sense of where sound is coming from |
| Motion | Avatar movement in the 3D room, including walking up to a station |
| Voice | Spoken conversation, with the option to listen on a mic and talk back |
| Output | Composition and live playing, mix and master to MP3, rendered video with visuals |

## Forge 937

<img src="images/forge937.jpg" alt="forge937.com" width="320">

[forge937.com](https://forge937.com) is the studio site. Logos, profile pictures, and custom websites, built from scratch for people and businesses. Live client work includes the sites below.

### Hardening for hire

The same release hardening used on KryptX and KryptX Browser is offered as hardening for hire. The methods stay private. The result is an app that is tamper-proof, resists reverse engineering, and resists snooping. The work is to ship a build that stays strongly secure, without turning the client's product inside out in public.

It is not limited to Android apps. Websites, desktop software, operating systems, and anything else built on code can be audited and hardened the same way.

**Coming next:** a secure operating system for phones and PCs.

### JED-43

<img src="images/jed43-home.jpg" alt="jed43.com home, with the record player" width="320">

[jed43.com](https://jed43.com) is the music site for JED-43 (jusBrowZin). It has a record player with twelve songs from the archive. Pick a record, drop the needle, and play. The site is its own product, with a look and a listening experience built for the catalog rather than a generic player.

### Jewell Art

<img src="images/jewell-art.jpg" alt="Jewell Art, tattoos by Bryan Jewell" width="320">

[Jewell Art](https://jewell-art.pages.dev) is the site for Bryan Jewell's tattoo work at Legacy Tattoo Parlor in Springboro, Ohio. It shows his portfolio and makes it easy to get in touch about a session. The site was designed and built for his shop, so a visitor can see the work and reach him without digging around.

### Shadowblade Gaming

<img src="images/shadowblade-gaming.jpg" alt="Shadowblade Gaming" width="320">

[Shadowblade Gaming](https://shadowbladegaming.com) is a gaming social site for friends. People can request co-op play, share screenshots and videos, and talk about what they're playing. It also has an in-depth museum of game history.
