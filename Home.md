# Artemis Lime
Artemis Lime is a wirelessly networked [handheld game console](https://en.wikipedia.org/wiki/Handheld_game_console), it is primarily targeting the [m5 core2](https://docs.zephyrproject.org/latest/boards/m5stack/m5stack_core2/doc/index.html) but it can target any chipset that is Bluetooth LE Extended Advertising capable.

The game console is capable of loading programs and user accounts off a microSD card. If on its native m5 board it has a touchscreen GUI with 3 capacitive buttons. On other boards it operates as a USB UART terminal device with a command line variant of its user interface.

## Install
```shell
$ west build -b m5stack_core2/esp32/procpu app -p
$ west flash
```

## Dependencies
- [Zephyr/West](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)
- `$ pip install asyncio pykwalify pyserial requests numpy pyyaml`

## Contributors
Ibtisam Aslam - 46476470  
Emily Good - 47453311  
Sioryn Willett - 43926200