# Forge 937

Forge 937 is a design and development studio. It creates logos, profile pictures, and custom websites, and builds its own apps and sites.

This is a public showcase of that work. The products here are not for sale yet. If you would like to test any of them, please email lookingforwork2026@proton.me.

Each website, and the studio, also has its own app.

## KryptX

<img src="images/kryptx.jpg" alt="KryptX malware scanner" width="320">

KryptX is an all-in-one Android security suite, built to work with KryptX Browser as the most secure browser-and-suite combo we could design. A VPN, a crypto wallet, a firewall, a vault, and a malware scanner live in one app. It is post-quantum ready, it encrypts your files and data across the suite, and every release is hardened, obfuscated, and minified so even the APK itself resists reverse engineering.

### The suite

This is the shield around the phone — and a guided path to lock it down. The first thing you see is a **phone security score from 0 to 100**, drawn from a lockdown audit of how the device is actually set up. Weak spots pull the number down; each fix you make, with a button that takes you to the right setting, pushes it up. The goal is simple: keep hardening the phone until that score is at the top.

- **Phone security score (0–100).** This is the guided path to a fully secured phone. It rates the lockdown audit as a single number you can watch rise, so you always know where you stand and what to do next — instead of guessing whether the phone is actually safe.
- **Encryption at rest and in transit.** What KryptX stores on the phone is encrypted, including your vault and wallet data. When the VPN is on, your traffic moves through a protected tunnel, and the app's own connections stay on secure channels. It uses strong, modern cryptography, including post-quantum protection. If someone copies the files off the phone, or watches the network, they should meet a locked door, not your life in the clear.
- **Keys stay on the phone, in hardware.** Sensitive keys are kept in the phone's hardware-backed keystore and unlocked with your fingerprint, face, or device PIN. The point is simple: your secrets are not sitting in a plain file that an attacker can lift and use later.
- **App lock.** A secure lock screen over KryptX itself, with a PIN or biometrics, that guards everything inside the app — the wallet, the vault, the logs, all of it — if someone picks up the phone.
- **VPN.** Turn it on and, while it is connected, you can send all of your traffic through the tunnel so nothing quietly splits off and leaks. If the connection fails, KryptX does not cut off your whole internet on its own; it uses Android's Always-on VPN and "Block connections without VPN" when you want the system to keep protection up and block traffic until the tunnel is back. The firewall, DNS blocking, and intrusion alerts can still run when the VPN is off.
- **Firewall.** You decide what gets through. Run it beside the VPN, or on its own. When you want everything stopped, one control shuts it down. This is the everyday gate on the phone, not a setting you have to go hunting for.
- **Private DNS.** Lookups can go through encrypted, filtered DNS, so the names of the sites and servers you reach are not left in the clear. KryptX also warns when Android's own Private DNS would compete with that protection.
- **Port and probe protection.** KryptX watches for port scans and repeated probes against the phone and can block the source, so a scan of your ports does not get a free look.
- **Vault.** A locked place for your files and data, encrypted and opened only by you. It protects what you store in KryptX, so private documents are not just sitting in ordinary storage.
- **Malware scanner and antivirus.** Check what is on the phone, catch threats, and isolate what should not be there in a virus vault. When something looks wrong, KryptX can walk you to the fix instead of leaving you to guess.
- **Intrusion detection.** You get a clear alert when something tries to get in — a blocked connection, a probe, a suspicious move — with the chance to allow or block it. You are not finding out after the fact in a buried log.
- **Cell tower security.** KryptX makes sure your phone is talking to the right towers. It watches for fake cells and IMSI-catchers, and for a sudden downgrade to a weaker, poorly encrypted network, then alerts you the moment something looks wrong, so you can leave or switch off 2G before anyone listens in.
- **Wi-Fi safety.** It checks the network you joined and can warn about open or outdated Wi-Fi and look-alike "evil twin" access points, so a fake hotspot does not silently read your traffic.
- **Cache cleaner.** One control to clear app caches across the phone, freeing space and leftover data without touching logins. You choose when it runs.
- **Kill apps.** Shut down apps that are still running in the background, so something you thought you left does not keep sitting in memory.
- **Junk sweep.** A cleanup pass for leftover junk on the phone, so temporary clutter does not pile up beside the cache cleaner.
- **File shredder.** Secure delete for files you choose: they are overwritten and then removed, so a normal delete is not the last word. This cannot be undone, which is the point when you really want something gone.
- **Location lockdown.** You can tighten or cut off location access so apps and the network are not quietly following the phone.
- **Bloatware tools.** Help removing or steering you through leftover manufacturer apps you do not need, so the phone is not carrying extra software you never asked for.
- **Anti-tamper protection.** Shipped builds are hardened, obfuscated, and minified, and the app is built to refuse a package that has been tampered with. The code on the phone is secured against reverse engineering, not just the features around it.

### The wallet

The wallet is not a bolt-on. It lives in the same locked-down app, behind the same hardware-backed keys, and it is built so a careless paste or a look-alike address does not empty an account.

- **Your recovery phrase is locked down.** It is stored with a hardware-backed key and unlocked with your fingerprint, face, or device PIN when it is needed, then cleared from memory. You are not leaving the keys to the kingdom in a notes file.
- **Secure, encrypted transactions.** Sends are approved by you and handled under the same encryption as the rest of the suite. The wallet is built so a transaction has to match what you meant to sign. For the coins that work that way, it moves to a fresh address after a receive, so you are not reusing a target.
- **Tested on every network it supports, including mesh.** Bitcoin, Litecoin, Dogecoin, and Ethereum are in the wallet, and mesh is there for moving value when a normal connection is not. The source tests cover each of those, including mesh.
- **Anti-scam checks before you send.** KryptX checks that an address is real for the coin you picked. It catches look-alike and hidden-character tricks, refuses a web link posing as an address, and blocks payment links that try to smuggle in something other than a straightforward send. It also watches for address-poisoning lures in your history, the kind of scam that plants a nearly identical address and hopes you copy it next time. Before a large typo becomes a permanent mistake, the wallet can stop an amount that cannot exist.

## KryptX Browser

<img src="images/kryptx-browser.jpg" alt="KryptX Browser start page" width="320">

KryptX Browser is a private Android browser from the same studio, built to work with the KryptX suite as the most secure browser-and-suite combo we could design. It is a full browser, private by default. Every release is hardened, obfuscated, and minified so the APK itself resists reverse engineering.

- **HTTPS enforcement.** You are taken to a secure connection. If a site is still on plain HTTP, you get a warning and a clear choice, not a silent downgrade that leaves the page open to tampering.
- **Script blocking.** A shield lets you allow, block, or trust scripts per site. A page does not get to run whatever it wants just because you opened a link.
- **Tracker and ad blocking.** Trackers and ads are stopped as you browse, including requests hiding inside a page, so more of the web is not quietly profiling you.
- **Optional content blocking.** A stronger blocker is there when you want tighter filters on top of the built-in protection.
- **Fingerprint protection.** The browser limits the small signals sites use to tell phones apart, so you are harder to follow from site to site.
- **Cookie controls.** Third-party cookies are blocked, Global Privacy Control and Do Not Track are sent, and cookie banners can be rejected for you. Other sites do not get a free pass to follow you around.
- **Encrypted DNS.** Lookups can go through encrypted DNS, including when you want that path even with the KryptX VPN on, so the names of the sites you visit are not left in the clear.
- **WebRTC leak protection.** WebRTC is kept from quietly exposing your address while a page is open.
- **Private by default.** Closing a tab or leaving the app wipes that session's browsing data. One-tap Burn clears everything and starts clean. You can lock the app with biometrics or your device PIN, and you can block screenshots when you want the screen kept private.
- **Site permissions.** Camera, microphone, location, and similar access are asked per site and stay under your control, instead of being granted once and forgotten.
- **A real browser.** Tabs, a search-capable address bar, bookmarks, downloads, find-in-page, reader view, a QR scanner, and a desktop-site option are all built in. It is meant to work alongside the rest of the KryptX suite, so protection and browsing are one story, not two apps that ignore each other.

## The live studio

<img src="images/jed43-studio.jpg" alt="The live studio's 3D room, with an avatar walking the stage" width="320">

<img src="images/studio-red-room.jpg" alt="Song arranger with tracks" width="200">
<img src="images/studio-mixer.jpg" alt="Mixer" width="200">
<img src="images/studio-piano.jpg" alt="Piano with step sequencer" width="200">
<img src="images/studio-analog-synth.jpg" alt="Semi-modular analog synth" width="200">
<img src="images/studio-violin.jpg" alt="Violin and strings" width="200">

The live studio is its own project. It lives inside jed43.com, but it is a separate product: a full music studio in the browser, with instruments, tracks, a drum kit, a mixer, recording, and AI help. You can also walk a 3D room with an avatar. The studio is password-gated. Friends can jam together and save their work. Coming soon: virtual reality and augmented reality support.

## Grok Vision

<a href="images/grok-vision-ember.mp4"><img src="images/grok-vision-ember.jpg" alt="Ember in the live studio's 3D room, taking selfies" width="320"></a>

<video src="images/grok-vision-ember.mp4" poster="images/grok-vision-ember.jpg" controls playsinline width="320">Grok Vision in the live studio. If the video does not play here, open the image above.</video>

<sub><i>Early pre-build footage, recorded before the avatar and graphics upgrade. The current studio looks like the 4K shots above.</i></sub>

<img src="images/grok-vision-senses.jpg" alt="Grok Vision in action: the 3D room, what Grok sees with distance labels on each instrument, a top-down map, and what it hears" width="720">

<img src="images/grok-vision-view1.jpg" alt="Grok Vision video rendering: piano and arp frames over a heat spectrogram, 20s build-up in D minor at 129 BPM" width="480">

Grok Vision gives Grok eyes, ears, and a voice in the live studio's 3D room. It sees what's around the avatar in both first and third person, walks the room, and knows where every instrument is and how far away each one is. It detects movement and sound, listens for audio cues, picks up the mood or emotion of the music, and talks with you. Grok can play live, compose chords, notes, and entire songs, and mix and master a song live on the studio's mixer board, then send back an MP3. It can also render videos with visuals, like the heat spectrogram and instrument views above, and it shows a heat map of the sound with a live view of the space. Coming soon: playing video games, including mapping a USB controller; the concept already works for emulated games on a website.

## Forge 937

<img src="images/forge937.jpg" alt="forge937.com" width="320">

[forge937.com](https://forge937.com) is the studio site — logos, profile pictures, and custom websites, built from scratch for people and businesses. Live client work includes the sites below.

### JED-43

<img src="images/jed43-home.jpg" alt="jed43.com home, with the record player" width="320">

[jed43.com](https://jed43.com) is the music site for JED-43 (jusBrowZin). It has a record player with twelve songs from the archive. Pick a record, drop the needle, and play. The site is its own product, with a look and a listening experience built for the catalog rather than a generic player.

### Jewell Art

<img src="images/jewell-art.jpg" alt="Jewell Art, tattoos by Bryan Jewell" width="320">

[Jewell Art](https://jewell-art.pages.dev) is the site for Bryan Jewell's tattoo work at Legacy Tattoo Parlor in Springboro, Ohio. It shows his portfolio and makes it easy to get in touch about a session. The site was designed and built for his shop, so a visitor can see the work and reach him without digging around.

### Shadowblade Gaming

<img src="images/shadowblade-gaming.jpg" alt="Shadowblade Gaming" width="320">

[Shadowblade Gaming](https://shadowbladegaming.com) is a gaming social site for friends. People can request co-op play, share screenshots and videos, and talk about what they're playing. It also has an in-depth museum of game history.
