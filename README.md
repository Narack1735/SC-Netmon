[README.txt](https://github.com/user-attachments/files/36019886/README.txt)
SC NetMon
=========

A companion for Star Citizen on Linux and Windows:

* a **cockpit window**: character vitals, ship, flight, shields and hull, warning lights,
  threat level, resources at your location, session log, earnings and trip computer;
* an **OpenDeck plugin**: drawn status keys, ship-function keys that press your own game
  bindings, and automatic page switching for what you're doing.

It reads the game's own local telemetry service on 127.0.0.1:2942. It never talks to CIG's
servers, and the only thing it ever sends is the keyboard binding of a deck key you press
yourself (no automation: nothing is pressed for you).


1. Install and run it
--------------------
**Linux:** unpack `sc-netmon-linux-x86_64.tar.gz` and run `./install.sh` inside it (no root
needed). It installs the program, a "SC NetMon" entry in your application menu, a
`sc-netmon` command, and the OpenDeck plugin if OpenDeck is set up. Start it from the menu or
with `sc-netmon --app`. `./uninstall.sh` removes it again (your settings and sessions stay).
This build needs a recent glibc (the installer checks and tells you); on older systems,
build from source (section 6).

**Windows:** double-click `sc-netmon.exe` (or run `sc-netmon.exe --app`).

The first time, it turns on the game's telemetry for you, and a banner says so (with Undo):

* Windows: it sets the user environment variable `GRPC_CLIENT_SERVER_ENABLED=true`.
* Linux: it adds the same setting to the game's Wine prefix (`user.reg`, found from the
  running game or `~/Games/star-citizen`). It only edits the file while that prefix's Wine is
  closed, and keeps a backup as `user.reg.sc-netmon.bak`; if the game is open, it waits and
  asks you to close it.

Then fully close the RSI Launcher (including its tray icon) and the game, and start them
again so they pick the setting up. That's the only setup step.

If the game is running but the window says its telemetry isn't on, the game was started
before the setting existed: restart the launcher and the game.


2. The cockpit window
---------------------
The window waits for the game and connects by itself. Highlights:

* **Threat** (Calm / Alert / Danger) in the top bar, with a tone only when it rises; low
  oxygen beeps; radiation ticks like a Geiger counter. The "Sound" pill mutes all of it.
* **Time left** for hydrogen, oxygen and body temperature when they're running down.
* **Resources here**: in a mining or salvage ship, a mining ground vehicle, or on foot, the
  card shows what the harvestable map lists for your location, exactly as the map shows it.
  On game builds that don't report your location (LIVE 4.10), pick it from the list once;
  it's remembered. "Map" opens the harvestable map at that place.
* **Voice callouts**: a calm ship-computer voice says what happened ("Missile lock", "Rear
  shields down", "Oxygen low", "Entering armistice zone", "Quantum drive ready" ...) instead
  of a tone where there's a line. The "Voice" pill sets volume and which kinds of callout
  you hear; the "Sound" pill mutes everything.
* **Quantum**: the jump in progress (destination, progress, ETA, spool; 5.0) and the trip log
  (distance, flights, jumps, last jump).
* **Server and performance** (5.0): ping, packet loss, server FPS and hitches, your FPS, GPU
  and VRAM, shard, with a one-minute ping graph and a warning when the server struggles.
* **Shields**: faces are labelled on the ring. The game doesn't say which face is which, so
  after a hit from a known side, check "Last hit" and set the face in "Face map"; the shield
  face deck keys and "Rear shields down" style warnings follow it.
* **Session** card: wallet, earnings and aUEC per hour, and recent events. When you log off
  (or close the window) a summary is shown and saved.
* **Trip** card: distance, flights, quantum jumps and hydrogen used.
* **Deck builder** (top bar): makes ready-made OpenDeck pages; see section 4.


3. The OpenDeck plugin
----------------------
Install OpenDeck first. Then install the plugin:

* **Windows**, from the unpacked folder:

      powershell -ExecutionPolicy Bypass -File tools\install_opendeck.ps1

* **Linux**: `./install.sh` in the package does it for you (OpenDeck must have been run once).
  From a source checkout after building: `tools/install_opendeck.sh`.

Restart OpenDeck and look for the "SC NetMon" category. Keys include Auto profile, Profile
switch, Power, Ship function (79 functions: flight, combat, mining, salvage, tractor beam,
turret), Vital, Fuel, Landing gear, Warning light, Environment, Threat level, Quantum,
Contract, Location, Wallet, Resources, Performance (ping, loss, server/client FPS, GPU/VRAM,
shard or a network summary, with one-minute graphs; 5.0) and Link.

Ship-function keys use your game key bindings. Functions the game leaves without a keyboard
key show "UNBOUND" until you bind one in the game's Controls options; the deck picks up new
bindings by itself.

Auto profile and the Profile switch key need OpenDeck: Elgato's Stream Deck app only lets a
plugin switch to profiles bundled with it. All other keys also work in Elgato's app.


4. Automatic page switching (Auto profile)
------------------------------------------
The Auto profile key switches your deck to the right page for what you're doing: a startup
page when you sit in a cold ship, a flight page after takeoff, a combat page when you're
shot at, and so on.

**Quick way:** in the cockpit window, click "Deck builder" (with OpenDeck closed), tick the
pages you want and "Also set the Auto profile rules". It makes the pages with the keys
already placed, and rules like the ones below to switch between them. It never changes your
existing pages, and your old rules are kept as a .bak file.

**By hand:**

1. Make one OpenDeck page (profile) per situation, for example Startup, Flight and Combat,
   and put the keys you want on each.
2. Put the "Auto profile" key (SC NetMon category) on any page, and open its settings.
3. Click "Add rule" for each line below, choosing "When" and the "Profile" to show.
   Rules are checked **top to bottom** and the first match wins, so the order matters:

   | # | When             | Profile | Why it's in this position                          |
   |---|------------------|---------|----------------------------------------------------|
   | 1 | In combat        | Combat  | First, so a fight always wins over everything else |
   | 2 | Ship powered off | Startup | Sitting down in a cold ship opens the startup keys |
   | 3 | Taking off       | Flight  | Leaving the pad switches to flight                 |
   | 4 | Landed           | Startup | Back on the pad: shutdown keys                     |
   | 5 | Pilot seat       | Flight  | Everything else in the pilot seat                  |

   Optional extras, placed above "Pilot seat":

   | When                                | Profile | Ships                    |
   |-------------------------------------|---------|--------------------------|
   | In a turret                         | Turret  |                          |
   | Pilot seat + Ship role Light Mining | Mining  | Prospector, ROC, Golem   |
   | Pilot seat + Ship role Medium Mining| Mining  | MOLE                     |
   | Pilot seat + Ship role Light Salvage| Salvage | Vulture, Fortune         |
   | Pilot seat + Ship role Heavy Salvage| Salvage | Reclaimer                |
   | Landing approach                    | a landing page |                   |

   Ship career and Ship role are optional filters on each rule; leave them on "any" for
   rules that should apply in every ship.
4. "No telemetry for 10 s" (top of the settings) chooses the page used when the game isn't
   sending data; Default is fine.

**How it behaves:**

* It only switches when your situation changes and has held for a second, so it never
  fights you. A page you pick by hand with an SC NetMon "Profile switch" key stays until
  your situation changes again. Use these keys rather than other plugins' profile keys:
  OpenDeck lets only one plugin switch pages at a time.
* "In combat" turns on with RADR, MISL or HIT warnings, shields or hull dropping, or your
  own guns firing, and stays on for 20 s after the last sign.
* "Taking off" means: power on, landed in the last minute, now climbing faster than about
  2 m/s and below about 1 km. It ends above 1 km or after you stop climbing for 5 s.
* Mining, salvage, scanning, missile, refuel and quantum modes, master mode (NAV / SCM),
  "In armistice zone", location, contracts and crime stat come from the game's 5.0
  telemetry; on LIVE 4.10 they stay empty, and quantum is worked out from speed instead.
* Press the Auto profile key to pause or resume switching.
* After you pick the same page by hand three times in the same situation, the Auto key
  shows "rule idea": open its settings to add that rule with one click.


5. Notes
--------
* Key presses go to the focused window, like a real keyboard: keep the game focused.
* Key bindings: defaults are built in; your rebinds are read from the game's
  `user/client/0/Profiles/default/actionmaps.xml` automatically.
* After a game patch, the window says so; ship names and roles come from your game-data
  export and can be rebuilt with the "Rebuild names" button.

**Linux**

* Key presses use a virtual keyboard on `/dev/uinput`; your user needs write access to it.
  If it doesn't have it, `./install.sh` prints the one command (a udev rule, needs your
  password) that allows it; everything else works without it.
* Files: settings `~/.config/sc-netmon`, sessions `~/.local/share/sc-netmon/sessions`,
  ship pictures `~/.cache/sc-netmon`.
* Sounds play with PipeWire's `pw-play` (or `aplay`).

**Windows**

* If you run Star Citizen as administrator, OpenDeck must run as administrator too, or
  Windows blocks the key presses (a Windows rule for elevated windows).
* The program isn't code-signed, so SmartScreen may warn the first time you run it.
* Files: settings `%APPDATA%\sc-netmon`, sessions `%LOCALAPPDATA%\sc-netmon\sessions`,
  ship pictures `%LOCALAPPDATA%\sc-netmon\cache`.
* The game is found from the running StarCitizen.exe; if it isn't running, the default
  `C:\Program Files\Roberts Space Industries\StarCitizen\LIVE` is used.


Credits
-------
* Voice callouts: Piper text-to-speech (https://github.com/rhasspy/piper), voice "Alba"
  (en_GB-alba-medium), trained on a dataset from the University of Edinburgh
  (https://datashare.ed.ac.uk/handle/10283/3270), licensed CC BY 4.0. Generated with
  tools/gen_voice.py.
* Ship pictures: scorg.tools, used with permission.


6. Building from source
-----------------------
Rust (stable) is needed; `protoc` is not.

    python3 -I tools/gen_resources.py ../harvestables_report   # resource table from the map
    cargo build --release
    cargo test --release
    tools/install_opendeck.sh                                   # Linux plugin
    tools/package_linux.sh                                      # dist/sc-netmon-linux-x86_64.tar.gz
    tools/package_windows.sh                                    # dist/sc-netmon-windows.zip

The Windows package is cross-compiled from Linux (`rustup target add
x86_64-pc-windows-gnu` and mingw-w64).
