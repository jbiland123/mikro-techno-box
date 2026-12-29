# Mikro Techno Box

Techno-Groovebox im Browser für die Maschine Mikro MK2, dazu ein Visual für Beamer und Gäste. Reines HTML und JavaScript, kein Build-Schritt.

## Aufbau

| Pfad | Zweck |
|---|---|
| `index.html` | Techno Box: Pads, Sequencer, Effekte, eigene Sounds, Mikrofon |
| `visual/?dj` | Visual mit allen Reglern, für den DJ |
| `visual/` | Visual für Gäste, verbindet sich selbst mit dem DJ |
| `visual/peerjs.min.js` | PeerJS 1.5.4 (MIT), stellt die Verbindung zu den Gästen her |

## Voraussetzungen

- Chrome, Edge oder Opera. Safari kann kein Web-MIDI.
- Online nur über **https://**, sonst sperrt der Browser MIDI, Mikrofon und Tonaufnahme.
- Unter Windows der Treiber «Maschine Mikro MK2 Controller Driver» von Native Instruments. An der Mikro mit SHIFT + F1 in den MIDI-Modus schalten.

## Mit Serato

1. In Windows Realtek als Ausgabe wählen, in Serato «Use Laptop Speakers» einschalten.
2. In der Techno Box auf «Visual öffnen» klicken.
3. «Ton vom PC», dann «Gesamter Bildschirm» und «Systemaudio teilen» wählen.
4. «Für alle senden» klicken. Gäste öffnen `visual/`.

## Gut zu wissen

- Patterns, Belegung und eigene Sounds liegen nur im Browser des jeweiligen Geräts.
- An Gäste gehen nur Pegel, Farben und Szenen, nie der Ton.
- Zum Verbinden dient der öffentliche PeerJS-Server. Für einen eigenen `PEER_SERVER` in `visual/index.html` setzen.
- `?dj` ist kein Passwortschutz.
