# LibreELEC

 - https://libreelec.wiki
 - https://libreelec.wiki/installing_libreelec_on_the_rpi


Steps

1. Gparted: Do your Partition table (optional)
1. Gparted: Format as ext4 (optional)
2. Download from libreelec the USB Creator (optional)
3. Mount the SD
3. Install to SD with USB Creator **or** do https://libreelec.wiki/installation#installing
4. Have a beer

ssh: root/libreelec

Configure Audio :)



# Berryboot

[Berryboot: updating Openelec](https://github.com/maxnet/berryboot/issues/151)

1) Download openelec system files. Get the *SYSTEM* file

For example:
http://releases.openelec.tv/OpenELEC-RPi2.arm-8.0.4.tar

2) Clone your Openelec from berryboot

3) Connect to your openelec, enable ssh

4) Connect via SFTP. Replace in /var/media/berryboot/images the SYSTEM file downoladed previously

