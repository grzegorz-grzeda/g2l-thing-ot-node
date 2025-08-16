# G2L Thing OT Node
Open Thread node from G2Labs

## Hardware design
The device features:
- nRF52840 MCU in a [ProMicro (nice!nano) nRF52840 board](https://nicekeyboards.com/docs/nice-nano/) 

## Firmware
Written under [ZephyrOS](https://docs.zephyrproject.org/latest/index.html). Can be fairly easily ported to any other ARM-CortexM based MCU, thanks to Zephyr's device tree magic.


### Compile and run
Inside a zephyr environment:
```
west build -b promicro_nrf52840/nrf52840/uf2
west flash
```

## OpenThread
For now, for the device to join a network you must:

1. Go to your OTBR or any router with commissioner functionality
    ```bash
    $ sudo ot-ctl
    commissioner start
    commissioner joiner add * 998877
    ```
2. Go to the USB PD PSU device's shell
    ```bash
    usb-pd-psu> ot thread stop
    usb-pd-psu> ot joiner start 998877

    # after joining finished

    usb-pd-psu> kernell reboot
    ```

## Tasks
- [ ] BLE beacon functionality
- [ ] SMP server with UDP transport
- [ ] Open Thread support (joiner and commissioner)

## Copyright
2025 G2Labs Grzegorz Grzęda under MIT license