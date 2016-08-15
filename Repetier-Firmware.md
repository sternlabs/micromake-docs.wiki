## Building

- clone `https://github.com/repetier/Repetier-Firmware`
- checkout `master`
- copy [pulley/Configuration.h](https://github.com/sternlabs/micromake-docs/blob/master/pulley/Configuration.h) over
- plug the USB cable (make sure the printer is ON)
- open the Arduino IDE, *Ctrl+O* find `Repetier.ino`
- click **upload** (second button top left corner)

### Errors

    `stepperWait' referenced in section `.text'

https://github.com/repetier/Repetier-Firmware/pull/564