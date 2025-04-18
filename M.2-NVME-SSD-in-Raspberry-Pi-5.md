**PCIE CONFIG**

```
sudo nano /boot/firmware/config.txt
```

Add to bottom of /boot/firmware/config.txt

```
dtparam=pciex1
```

Note: You could also just add the following (it is an alias to the above line)`

```
dtparam=nvme
```

Optionally, you can control the PCIe lane speed using this parameter`

```
dtparam=pciex1_gen=3`
```



**BOOTORDER**

Edit the EEPROM on the Raspberry Pi 5.`

```
sudo rpi-eeprom-config --edit`
```

Change the BOOT_ORDER line to the following:`

```
BOOT_ORDER=0xf416`
```

Add the following line if using a non-HAT+ adapter:`

```
PCIE_PROBE=1`
```

