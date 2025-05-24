**PCIE CONFIG**

```
sudo nano /boot/firmware/config.txt
```

Add to bottom of /boot/firmware/config.txt



```
dtparam=nvme
dtparam=pciex1_gen=2
```



**BOOTORDER**

Edit the EEPROM on the Raspberry Pi 5.

```
sudo rpi-eeprom-config --edit
```

Change the BOOT_ORDER line to the following:

```
BOOT_ORDER=0xf416
PCIE_PROBE=1
```

