# BiodataSonificationBreadboardKit
Biodata Sonification kit using breadboard, for Arduino Uno 'Sheild'

## Scale selection

The scale menu offers 31 choices using non-empty combinations of the five scale-selection LEDs. Patterns below are read **left to right as pins 3, 5, 6, 9, and 10** (`1` = on). The knob traverses them in steps: first patterns with one LED on, then two, three, four, and finally all five. Within each group, combinations proceed from the leftmost LED toward the right. The sixth LED (pin 11) remains reserved for control-voltage output.

| Scale | LED pattern |
|---|---:|
| Chromatic | `10000` |
| Major | `01000` |
| Diatonic minor | `00100` |
| Indian | `00010` |
| Minor | `00001` |
| Minor pentatonic | `11000` |
| Major pentatonic | `10100` |
| Dorian | `10010` |
| Phrygian | `10001` |
| Lydian | `01100` |
| Mixolydian | `01010` |
| Locrian | `01001` |
| Harmonic minor | `00110` |
| Melodic minor | `00101` |
| Diminished (whole-half) | `00011` |
| Diminished (half-whole) | `11100` |
| Whole tone | `11010` |
| Minor blues | `11001` |
| Major blues | `10110` |
| In Sen | `10101` |
| Hirajoshi | `10011` |
| Double harmonic | `01110` |
| Hungarian minor | `01101` |
| Neapolitan minor | `01011` |
| Neapolitan major | `00111` |
| Persian | `11110` |
| Enigmatic | `11101` |
| Prometheus | `11011` |
| Augmented hexatonic | `10111` |
| Major bebop | `01111` |
| Minor bebop | `11111` |
