# Welcome to the tpm2-software wiki!

## Change TPM SPI frequency
In case of the TPM module is connected via wires to the Raspberry Pi, it might be necessary to reduce the SPI frequency.

**Install device tree compile**
```shell
pi@rpi:~ $ sudo apt install device-tree-compiler
```

**Get Linux kernel**

Get actual Linux kernel
```shell
pi@rpi:~ $ git clone --depth=1 https://github.com/raspberrypi/linux
```

Get latest released Linux kernel
```shell
pi@rpi:~ $ git clone --depth=1 --branch rpi-5.10.y https://github.com/raspberrypi/linux
```

**Edit and build device tree overlay of TPM driver to change SPI frequency to 10MHz**
```shell
pi@rpi:~ $ cd linux/arch/arm/boot/dts/overlays/
pi@rpi:~ $ nano tpm-slb9670-overlay.dts # spi-max-frequency = <10000000>;
pi@rpi:~ $ dtc -@ -Hepapr -I dts -O dtb -o tpm-slb9670-10.dtbo tpm-slb9670-overlay.dts
pi@rpi:~ $ sudo cp *.dtbo /boot/overlays/
```
