The Charcoal-16 has 65,536 memory addresses.
## Overview
| Address       | Use               |
|---------------|-------------------|
| 0xFFFF        | Gamepads          |
| 0xFFFE        | Speaker           |
| 0xFFFD        | Video Attributes  |
| 0xFB65-0xFFFC | Default Video Ram |
## Specifics
### Gamepads
The Charcoal-16 has two gamepads, each of which occupies half of the Gamepads byte.
Bits 1-8 are dedicated to the first gamepad, and 9-16 are dedicated to the second.
| Bit | Button |
|-----|--------|
| 1   | A      |
| 2   | B      |
| 3   | Start  |
| 4   | Select |
| 5   | Up     |
| 6   | Down   |
| 7   | Left   |
| 8   | Right  |
### Video Ram
### Video Attributes