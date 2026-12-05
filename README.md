# Forge 937

Forge 937 is a design and development studio. It creates logos, profile pictures, and custom websites, and builds its own apps and sites.

This is a public showcase of that work. The products here are not for sale yet. If you would like to test any of them, please email forge937@tutamail.com.

Each website, and the studio, also has its own app.

## KryptX

<img src="images/kryptx.jpg" alt="KryptX malware scanner" width="320">

KryptX is an all-in-one Android security suite, built to work with KryptX Browser as the most secure browser-and-suite combo we could design. A VPN, a crypto wallet, a firewall, a vault, and a malware scanner live in one app, with a phone-hardening audit that scores the device from 0 to 100. It is post-quantum ready. Data at rest is encrypted with a multi-cipher cascade that includes AES-256-GCM and XChaCha20-Poly1305. Network traffic uses TLS 1.3 with SPKI certificate pinning on the app's own HTTPS calls, and a WireGuard tunnel when the VPN is on. Keys live in the Android Keystore (StrongBox or TEE). Release builds are minified and obfuscated with R8, Android backup is disabled, and cleartext HTTP is off. The app runs in Android's application sandbox.

### The suite

The first thing you see is a **phone security score from 0 to 100**, drawn from a lockdown audit of how the device is actually set up. Weak spots pull the number down; each fix you make, with a button that takes you to the right setting, pushes it up. The goal is simple: keep hardening the phone until that score is at the top.

| Layer | What KryptX applies | Why it matters |
| --- | --- | --- |
| At rest | Multi-cipher cascade (AES-256-GCM, XChaCha20-Poly1305, and a third independent cipher-MAC stage) over vault, wallet, settings and related stores | A copied file is still ciphertext |
| In transit | TLS 1.3, SPKI pinning, WireGuard when the VPN is up, DNS-over-HTTPS | Stops quiet downgrades, impersonated hosts, and cleartext lookups |
| Keys | Android Keystore, hardware-backed (StrongBox when present, otherwise TEE), biometric or device PIN | Secrets are not sitting in a plain file |
| Runtime | Android app sandbox, `allowBackup` off, cleartext off, tight exported-component surface | Limits what other apps and backups can reach |
| Release | R8 minify + shrink + obfuscation, tamper check on the signed APK | The shipped binary resists casual reverse engineering |

- **Phone security score (0–100).** This is the guided path to a fully secured phone. It rates the lockdown audit as a single number you can watch rise, so you always know where you stand and what to do next.
- **Encryption at rest and in transit.** Stores on the phone — including the vault and wallet — are encrypted in a cascade of modern ciphers, starting with AES-256-GCM and XChaCha20-Poly1305. When the VPN is on, traffic moves through a WireGuard tunnel. The app's own HTTPS calls use TLS 1.3 and certificate pinning. If someone copies the files off the phone, or watches the network, they should meet a locked door.
- **Keys stay on the phone, in hardware.** Sensitive keys are generated and kept in the Android Keystore, hardware-backed on StrongBox or the TEE, and unlocked with fingerprint, face, or device PIN, including a CryptoObject-bound biometric prompt so the key only works after a real unlock.
- **App lock.** A secure lock screen over KryptX itself, with a PIN or biometrics, that guards everything inside the app — the wallet, the vault, the logs, all of it — if someone picks up the phone.
- **VPN.** A full-tunnel WireGuard VPN: while it is connected, you can send all traffic through the tunnel so nothing quietly splits off and leaks. KryptX does not cut off the whole internet on its own when the tunnel is down; it uses Android's Always-on VPN and "Block connections without VPN" when you want the system to keep protection up. The firewall, DNS-over-HTTPS filtering, and intrusion alerts can still run with the VPN off. Post-quantum protection is built into the suite's tunnel path where it is enabled.
- **Firewall.** You decide what gets through. Run it beside the VPN, or on its own. When you want everything stopped, one control shuts it down.
- **Private DNS.** Lookups can go through encrypted, filtered DNS-over-HTTPS, so the names you resolve are not left in the clear. KryptX also warns when Android's own Private DNS would compete with that protection.
- **Port and probe protection.** KryptX watches for port scans and repeated probes against the phone and can block the source.
- **Vault.** A locked place for files you choose to store, encrypted in the same cascade and opened only after an unlock. It protects what you put in KryptX, not the entire phone storage.
- **Malware scanner and antivirus.** Check what is on the phone, catch threats, and isolate what should not be there in a virus vault. When something looks wrong, KryptX can walk you to the fix.
- **Intrusion detection.** Clear alerts when something tries to get in — a blocked connection, a probe, a suspicious move — with the chance to allow or block it.
- **Cell tower security.** Watches the serving cell for signs of a fake tower or IMSI-catcher, and for a sudden downgrade onto a weaker, poorly encrypted network (including 2G). It warns you; it cannot block the tower itself.
- **Wi-Fi safety.** Checks the network you joined and can warn about open or outdated Wi-Fi and look-alike "evil twin" access points.
- **Cache cleaner.** One control to clear app caches across the phone, freeing space and leftover data without touching logins.
- **Kill apps.** Shut down apps that are still running in the background.
- **Junk sweep.** A cleanup pass for leftover junk beside the cache cleaner.
- **File shredder.** Secure delete for files you choose: overwritten, then removed, so a normal delete is not the last word.
- **Location lockdown.** Tighten or cut off location access so apps and the network are not quietly following the phone.
- **Bloatware tools.** Help removing or steering you through leftover manufacturer apps you do not need.
- **Anti-tamper and release hardening.** R8 minification, resource shrinking, and obfuscation on every release, plus a signer check so a repackaged APK is refused. The code on the phone is secured against reverse engineering, not just the features around it.

### The wallet

The wallet is non-custodial. The recovery phrase is created and kept on the phone. KryptX never sees it, cannot recover it, and has no buy, trade, or exchange feature. It lives on a FLAG_SECURE screen, behind the same Android Keystore keys as the rest of the suite, and it is built so a careless paste or a look-alike address does not empty an account. You can create a 12- or 24-word phrase, or restore from a phrase or from an encrypted backup file you chose a place for. A screen lock on the device is required before the wallet key will unlock.

Public addresses and balances can be shown without unlocking. Private keys are derived in memory only for signing and are never written to storage, then wiped. Sends take your approval. On Bitcoin, Litecoin, and Dogecoin, receive and change addresses rotate so you are not reusing a target. Ethereum uses checksummed addresses. You can receive with a payment QR, copy an address (the clipboard is cleared shortly after, and KryptX re-checks that nothing swapped it), and review history. USD Coin and Tether are built in, and you can add other Ethereum tokens; the wallet only builds a plain transfer, never an approval or a permit, which is what drainers ask for.

| Capability | What you get |
| --- | --- |
| Networks | Bitcoin, Litecoin, Dogecoin, Ethereum, plus mesh for moving value when a normal connection is not available. Tested on each, including mesh |
| Key storage | Android Keystore, hardware-backed (StrongBox or TEE); per-use biometric or PIN unlock on current keys |
| Backup | Password-protected encrypted backup of the phrase to a location you pick; older backup versions still restore. KryptX will never ask you to type your words into a website or a "support" form |
| Fees | Economy, Normal, and Fast / priority (the default), so you can pay for speed when you need the next blocks |
| Send / receive | Review and confirm before a send; QR for receive; optional send-all; mesh/offline send for plain coins when enabled (token transfers need a live connection) |
| Privacy on screen | FLAG_SECURE on the wallet tab, overlays from other apps hidden, taps through foreign overlays ignored |
| Safety gate | If the environment looks hostile, signing, revealing the phrase, and backups can be refused until you clean it up |

- **Your recovery phrase is locked down.** It is encrypted and wrapped under a hardware-backed Android Keystore key, unlocked with your fingerprint, face, or device PIN when it is needed, then cleared from memory. On current keys, each decrypt is a fresh check bound to that unlock, not a leftover "open for a while" window.
- **Secure, encrypted transactions.** Sends are approved by you, signed on-device, and handled under the same encryption as the rest of the suite. The wallet verifies that a transaction matches what you meant to sign. For the UTXO coins, it moves to a fresh address after a receive.
- **Backup and recovery.** Write the words down and keep them offline — KryptX cannot get them back for you. Or save an encrypted, password-protected backup file to a place you pick, and restore from that file or from the phrase later. A popup or site that asks you to type your words to "back up" or "sync" them is not KryptX.
- **Fee handling.** Pick Economy, Normal, or Fast / priority before you send. Fast is the default when you want the next blocks; Economy is there when you can wait.
- **Tokens, carefully.** USDC and USDT are built in, and you can add a token by contract. KryptX only ever constructs a transfer. It will not sign the approvals drainers rely on.
- **Tested on every network it supports, including mesh.** Bitcoin, Litecoin, Dogecoin, and Ethereum are in the wallet. Mesh is there to plan and sign a send when you are offline, then move it when a relay is available. Token transfers are not sent offline. The source tests cover each supported network, including mesh.
- **Anti-scam checks before you send.** Addresses are checked for the coin you picked, including checksums where the network has them. Hidden characters, look-alike letters, web links posing as addresses, and payment links that try to smuggle in a contract call or extra fields are refused. Address-poisoning lures in history — tiny or zero-value transfers from a nearly identical address — are flagged, and you are asked to re-confirm instead of copying from history. Impossible amounts are rejected. The clipboard is watched after a copy so a clipper cannot silently swap the destination. Wallet screens hide other apps' overlays.
- **Locks and biometrics.** The suite app lock, the device screen lock, and a fresh biometric or PIN check for key use all sit in front of signing and phrase access.

## KryptX Browser

<img src="images/kryptx-browser.jpg" alt="KryptX Browser start page" width="320">

KryptX Browser is a private Android browser from the same studio, built to work with the KryptX suite as the most secure browser-and-suite combo we could design. It is a full browser, private by default, running in Android's app sandbox with cleartext disabled and Android backup off. Release builds are minified and obfuscated with R8, and a signer check refuses a tampered package. Encrypted DNS, HTTPS enforcement, script and tracker blocking, fingerprint resistance, and cookie controls are first-class features, not optional afterthoughts.

| Control | Default posture |
| --- | --- |
| Transport | HTTPS-only, with a warning and an explicit choice if a site is still on HTTP |
| DNS | Encrypted DNS (DNS-over-HTTPS, with DNS-over-TLS where required), including when you want that path even with the KryptX VPN on |
| Scripts | Per-site shield: allow, block, or trust |
| Trackers / ads | Host and request blocking on, optional tighter content filters off until you turn them on |
| Cookies | Third-party cookies blocked; Global Privacy Control and Do Not Track sent; cookie banners can be rejected |
| Fingerprinting | Resist-fingerprinting style protections on (you can turn them off per site) |
| WebRTC | Kept from exposing your address |
| Session | Tab close and exit wipe session data; one-tap Burn clears everything |
| Lock | Optional app lock (biometrics or device PIN) and optional FLAG_SECURE (blocks screenshots) |

- **HTTPS enforcement.** Typed hosts go to HTTPS. Plain HTTP is not a silent downgrade: you get a warning and a clear choice.
- **Script blocking.** A shield lets you allow, block, or trust scripts per site.
- **Tracker and ad blocking.** Trackers and ads are stopped as you browse, including sub-requests on a page.
- **Optional content blocking.** A stronger filter set is there when you want tighter coverage on top of the built-in lists.
- **Fingerprint protection.** Limits the small signals sites use to tell phones apart.
- **Cookie controls.** Third-party cookies are blocked, Global Privacy Control (`Sec-GPC`) and Do Not Track are sent, and cookie banners can be rejected for you.
- **Encrypted DNS.** Lookups can go through DNS-over-HTTPS, and DNS-over-TLS where that is the working path, including when you want that even with the KryptX VPN on.
- **WebRTC leak protection.** WebRTC is kept from quietly exposing your address.
- **Private by default.** Closing a tab or leaving the app wipes that session's browsing data. One-tap Burn clears everything and starts clean.
- **Site permissions.** Camera, microphone, location, and similar access are asked per site and stay under your control.
- **Referrer trimming.** Referrers are reduced so a full origin path is not handed to the next site by default.
- **A real browser.** Tabs, a search-capable address bar, bookmarks, downloads, find-in-page, reader view, a QR scanner, and a desktop-site option are all built in. It is meant to work alongside the rest of the KryptX suite.

## The live studio

<img src="images/jed43-studio.jpg" alt="The live studio's 3D room, with an avatar walking the stage" width="320">

<img src="images/studio-red-room.jpg" alt="Song arranger with tracks" width="200">
<img src="images/studio-mixer.jpg" alt="Mixer" width="200">
<img src="images/studio-piano.jpg" alt="Piano with step sequencer" width="200">
<img src="images/studio-analog-synth.jpg" alt="Semi-modular analog synth" width="200">
<img src="images/studio-violin.jpg" alt="Violin and strings" width="200">

The live studio is its own product inside jed43.com: a full music studio in the browser, not a skin over a generic DAW. It is password-gated. Audio runs in the browser's realtime audio graph (instruments, a drum kit, tracks, a mixer, recording, and export). The stage is a WebGL 3D room you walk with an avatar, in first or third person, on a high-graphics path when the device can take it. Friends can jam together in a session and save their work. AI help is built in. Coming soon: virtual reality and augmented reality support.

| Surface | What it is |
| --- | --- |
| Arranger | Multi-track song view, clips, and arrangement |
| Mixer | Channel levels, routing, and a mix you can actually finish |
| Instruments | Piano and step sequencer, semi-modular analog synth, violin and strings, drum kit, and more |
| 3D room | WebGL stage, avatar movement, first- and third-person views |
| Session | Password-gated access, shared jam, saved work |
| Front end | Shipped studio scripts are minified and obfuscated for release |

## Grok Vision

<img src="images/grok-vision-senses.jpg" alt="Grok Vision in action: the 3D room, what Grok sees with distance labels on each instrument, a top-down map, and what it hears" width="720">

<img src="images/grok-vision-view1.jpg" alt="Grok Vision video rendering: piano and arp frames over a heat spectrogram, 20s build-up in D minor at 129 BPM" width="480">

Grok Vision is Grok's perception layer in the live studio's 3D room: vision, hearing, and voice, wired into the same WebGL stage and audio graph. It sees in first and third person. It builds a structured view of the room — what is in frame, how far it is, and in which direction — and it walks the space with the avatar. Hearing is listen-only: it taps the mix and the instruments without changing the sound, and it can show a heat-style spectrogram, pick up onsets, pitch, and who is playing what, and listen for musical cues and mood. Grok can talk with you, play live, compose chords, notes, and entire songs, and mix and master a song on the studio mixer, then send back an MP3. It can also render videos with visuals, like the instrument frames and spectrogram above. Coming soon: playing video games, including mapping a USB controller; the concept already works for emulated games on a website.

| Sense | What Grok gets |
| --- | --- |
| Vision | First- and third-person cameras, labeled objects in view, distance and bearing, a top-down map, stills when a look is needed |
| Hearing | Listen-only taps of the master and instrument buses, spectrogram, onsets, pitch, level, beat and key, directional cues relative to the avatar |
| Motion | Avatar pose and movement in the 3D room, including walking up to a station |
| Voice | Spoken conversation, with the option to listen on a mic and talk back |
| Output | Composition and live playing, mix and master to MP3, rendered video with visuals |

## Forge 937

<img src="images/forge937.jpg" alt="forge937.com" width="320">

[forge937.com](https://forge937.com) is the studio site — logos, profile pictures, and custom websites, built from scratch for people and businesses. Live client work includes the sites below.

### Hardening for hire

The same release hardening used on KryptX and KryptX Browser is offered as hardening for hire for other Android apps: R8 minification, resource shrinking, and obfuscation; cleartext disabled; Android backup disabled; a tight exported-component surface; TLS 1.3 and certificate pinning on the app's own network calls; and tamper checks so a repackaged binary is refused. The work is to ship a build that resists casual reverse engineering, without turning the client's product inside out in public.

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
