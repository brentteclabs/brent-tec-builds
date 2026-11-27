# Command Console

With the lid closed, this looks like a painted cabinet with three illuminated front panels. Then the lid rises, the lighting inside comes into view, and it becomes the Command Console. I built it so the cabinet itself can move and react as part of the Home Assistant setup.

![Command Console with the lid closed and the front panel lights on](command-console.jpg)

## Hardware

| Part of the build | What's there |
| --- | --- |
| Cabinet | Painted enclosure with a hinged top, geometric front trim, and translucent front sections that diffuse the light. |
| Lighting | WLED-controlled addressable lighting across the front and around the inside edge of the cabinet. |
| Lid motion | A motorized lift moves the lid. The controller provides separate directions, a stop action, and a lower limit switch to stop closing travel. |
| Motion controller | ESP32 running ESPHome, with a motor-drive stage between the controller and the lift. |
| Controls | Home Assistant brings the cover and lighting controls together. Lighting scenes can be changed independently of lid movement. |

The controller uses a travel timeout as well as the lower limit input. The motor and driver part numbers are still to be added to this hardware list.

## Lid demo

![Command Console lid opening while the front and interior lights change](command-console-lid.webp)

[Watch or download the Command Console demo (MP4)](command-console.mp4?raw=true)

The video shows the lift and lighting on the actual cabinet. The shared clip starts after the phone screen goes out of view and has its audio and location metadata removed.

[Home Assistant ecosystem](HOME-ASSISTANT.md) · [All builds](README.md)
