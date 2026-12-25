# pebble-my-watchface

⌚ My own Pebble watchface.

![](./resources/images/screenshot.png)

### Goals

* display hours and minutes in large font
* start vibration on each full hour, ex. `4:00`, `12:00`
* enable backlight which is disabled after couple seconds

## Build

Test on emulator:

```bash
pebble build && pebble install --emulator basalt
```

Deploy to device:

```bash
pebble build && pebble install --cloudpebble
```

## Help links

* https://github.com/JvetS/PebbleSimulator/blob/master/PebbleSimulator/pebble_fonts.h
* https://developer.repebble.com/guides/tools-and-resources/color-picker/
* https://developer.repebble.com/docs/c/Foundation/Event_Service/TickTimerService/#TimeUnits
* https://developer.repebble.com/docs/c/User_Interface/Light/

## License

[The MIT License](https://piecioshka.mit-license.org) @ 2026
