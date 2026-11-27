# Home Assistant ecosystem

The fun part of the home setup is making the hardware react to what’s actually happening. When a print is running, a light can show its progress across the room. A spoken alert can interrupt a speaker and then return it to its previous volume. The Command Console and Nuka-Cola Radio can join a lighting scene alongside the rest of the room.

## The hardware and what runs on it

| Hardware | What it does here |
| --- | --- |
| Home Assistant OS host | Runs the dashboards, device integrations, and automations. |
| ESP32-class WLED controllers and addressable LEDs | Run lighting effects on builds including the Command Console and Nuka-Cola Radio. |
| ESPHome ESP32 controllers | Handle custom hardware such as the Command Console's lid controls. |
| 3D printer and OctoPrint host | Supply print state and progress for the workshop dashboard and status lighting. |
| Cast-compatible speakers and displays | Handle music playback, spoken announcements, and glanceable dashboards. |
| Local storage and media hosts | Store and serve the local media library and support backups. Music Assistant and Jellyfin are part of the media setup. |
| Smart outlets and controlled loads | Bring supported equipment into the same power controls and health checks. |
| Cameras and recording host | Frigate handles event and recording review. The history settings were saved and read back from the running service. |

The actual host, printer, and audio model numbers still need a hardware inventory pass. The public equipment list stops at the details confirmed for this build.

## What has worked in real use

- **Printer status on a light.** A running print verified that OctoPrint progress could drive a WLED display. The setup also distinguishes heating, pause, cooling, and finish states.
- **Announcements that hand control back.** The audio queue skips unavailable speakers. Playback and restoration of the prior volume and mute state were tested with real endpoints.
- **Temporary lighting scenes.** A short effect can take over a light and put it back afterward. Live testing checked both the effect and restoration.
- **Dashboards and backups.** The consolidated dashboard definitions were deployed and read back. Encrypted backup jobs were verified as part of the maintenance work.

[Command Console](COMMAND-CONSOLE.md) · [Nuka-Cola Radio](NUKA-COLA-RADIO.md) · [Vault-Tec PC](VAULT-TEC-PC.md) · [All builds](README.md)
