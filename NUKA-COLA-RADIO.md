# Nuka-Cola Radio

This is a Fallout-inspired radio build with a pixel display built into the design. It can show a scrolling message, run a lighting preset, or turn into an equalizer while music is playing. The display and accent lighting have separate effects, so the whole front panel doesn’t have to move in the same way.

## Hardware

| Part | Build detail |
| --- | --- |
| Lighting controller | ESP32 running WLED |
| Main display | 24×8 addressable RGB matrix, 192 pixels |
| Accent lighting | Separate 14-pixel addressable strip |
| Total mapped LEDs | 206 across the matrix and accent |
| Audio-reactive display | LEDFx drives the matrix with a two-dimensional equalizer and the accent with its own linear equalizer |
| Scene and message control | Home Assistant can select presets and display short scrolling messages, then restore the previous look |

The matrix dimensions and accent count come from the configured, separately mapped outputs. The exact LED part number, power supply, audio electronics, and enclosure dimensions still need a hardware inventory pass.

[Home Assistant ecosystem](HOME-ASSISTANT.md) · [All builds](README.md)
