Output your EEPROM settings

    M205

Search for these lines containing `Extr.1 PID` (for the extruder) or `Bed PID` (for the heatbed)

    EPR:3 218 22.2000 Extr.1 PID P-gain/dead-time
    EPR:3 222 1.0800 Extr.1 PID I-gain
    EPR:3 226 114.0000 Extr.1 PID D-gain

The important part here are the types and positions, e.g. EPR:3 218 => type `3` position `218`

Start the autotune procedure (P0 = first extruder @ 180C)

    M303 P0 S180

Take the last output value, e.g.

    Kp: 16.84
    Ki: 1.45
    Kd: 48.77

And save it to the EEPROM:

    M206 T3 P218 X16.84
    M206 T3 P222 X1.45
    M206 T3 P226 X48.77
