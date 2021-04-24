You can copy over the compressed disk image from any GNU/Linux live usb using dd via the commands below as root.

Make sure to use fdisk -l to see and update your drive letters when using the dd command accordingly. Make sure the disk image is either downloaded to the home directory of the live usb/currently running Linux distro; or specify the external path if you have the CosmicMod disk image on an external disk by modifying the path to the image below. Use at your own risk, we are not responsible for incompetence or data loss.

First wipe/zero out the install disk the CosmicMod install image will be copied onto via the command below updating the drive that will be zeroed out and installed to. After zeroing out the install disk I recommend either unplugging it then plugging it back in without mounting it; or restarting the system if it is not an external disk so the kernel can update its info about the disk. Then copy over the diskimage to the disk. If you do not understand something hit us up on Discord for help via this link https://discord.gg/6n5GH5xwZe.

su - or sudo su - if you are using a noob distro.

For new school pcie/nvme ssds use the commands below; make sure to update the drive info.

fdisk -l

dd if=/dev/zero of=/dev/nvme0n1
restart your system then paste in the terminal commands below,

gunzip -c /home/mod/CosmicMod-2021.img.gz | dd of=/dev/nvme0n1 &&
sleep 1m &&
sync &&
sleep 5m &&
poweroff
For old school sata/usb hdd/ssd use the commands below instead and obviously update the drive letter.

fdisk -l

dd if=/dev/zero of=/dev/sda
restart your system or remove and reinsert external ssd/hdd then,

gunzip -c /home/mod/CosmicMod-2021.img.gz | dd of=/dev/sda &&
sync
reboot and enjoy your new system.

See post install page for initial passwords and more information.