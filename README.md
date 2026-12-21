# Corne Keyboard

Compiled QMK and Vial firmware plus keymap files for the Corne (CRKBD) rev1 split keyboard.

## Quick Start

> [!NOTE]
> Use [QMK CLI](https://docs.qmk.fm/newbs_flashing) for Linux
> `qmk flash -kb crkbd/rev1 -km default`.

### QMK

#### Flash firmware

1. Unplug the USB cable and disconnect the TRRS cable between the halves.
2. Open [QMK Toolbox](https://qmk.fm/toolbox) and click `Open` to select a `.hex` from `firmware/`, e.g. `firmware/crkbd_rev1_qmk-default.hex`.
3. Enable `Auto-flash`.
4. Plug USB into the left half only, double-press its physical reset button, and wait for the flash to finish and the device to disconnect.
5. Repeat steps 2–4 for the right half.
6. Reconnect the TRRS cable, then plug USB into the left half.

#### Edit keymap

Open [config.qmk.fm](https://config.qmk.fm/#/crkbd/rev1/LAYOUT_split_3x6_3) and select `crkbd/rev1` with layout `LAYOUT_split_3x6_3`. Click `Upload a QMK Keymap JSON File`, choose a file from `keymap/`, edit the layout, click `Compile`, then `Download Firmware` and flash the result with QMK Toolbox. Only QMK Configurator JSON exports can be imported - not KLE JSON. See [QMK Configurator step by step](https://docs.qmk.fm/configurator_step_by_step).

### Vial

> [!WARNING]
> Each half has its own Vial firmware file. Do not flash the left file to the right half or vice versa.

#### Flash firmware

1. Unplug the USB cable and disconnect the TRRS cable between the halves.
2. Open [QMK Toolbox](https://qmk.fm/toolbox) and click `Open` to select `firmware/crkbd_rev1_vial-default-left.hex`.
3. Enable `Auto-flash`.
4. Plug USB into the left half only, double-press its physical reset button, and wait for the flash to finish and the device to disconnect.
5. Repeat steps 2–4 for the right half using `firmware/crkbd_rev1_vial-default-right.hex`.
6. Reconnect the TRRS cable, then plug USB into the left half.

#### Edit keymap

Flash the Vial firmware first, then connect the keyboard and open the [Vial Desktop App](https://get.vial.today/download/) or [Vial Web](https://vial.rocks/). Vial detects the keyboard automatically. Click a key and choose its replacement. If the keyboard is not detected, it is not running Vial firmware. See [Vial first-time use](https://get.vial.today/manual/first-use.html).

## Communication

[GitHub Discussions](https://github.com/fathulfahmy/corne-keyboard/discussions) and [LinkedIn](https://www.linkedin.com/in/fathulfahmy) are available.

## Contributing

Contributions Welcome! You can contribute in the following ways.

- Create an Issue - [Propose a new feature](https://github.com/fathulfahmy/corne-keyboard/issues/new?template=feature-request.yml). [Report a bug](https://github.com/fathulfahmy/corne-keyboard/issues/new?template=bug-report.yml).
- Share - Share your thoughts on blog, social media, and others.
- Sponsor - Support the maintainers through GitHub Sponsors: [@fathulfahmy](https://github.com/sponsors/fathulfahmy).

For more details, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributors

Thanks to [all contributors](https://github.com/fathulfahmy/corne-keyboard/graphs/contributors)!

## Authors

[Fathul Fahmy](https://github.com/fathulfahmy)

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
