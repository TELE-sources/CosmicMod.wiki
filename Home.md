Your system must be uEFI capable.

Your system must be 64 bit (x86_64 aka amd64)

While the compressed disk image is not very large, you must have an install disk greater than 64 GB to install CosmicMod to since it will create swap space, a boot partition, and system partition.

Your GPU must be one of the below

For Intel greater than (newer than) or equal to Intel Gen 8 (Broadwell, Cherryview, intel i965, iris)

For AMD greater than (newer) or equal to GCN1.0+ (AMDGPU driver compatible)

For Nvidia you must have a card that is compatible with the Nouveau driver (most of their cards). I do not recommend Nvidia cards because their poor support of Linux open source graphics drivers. I have not tested Nvidia hardware to confirm it works with CosmicMod yet. Disable Optimus through the BIOS normally accessed by pressing F12 during boot.

You need to disable secure boot in your uEFI or your system may refuse to boot CosmicMod which is an issue that stems from the Gentoo stage 3 images not having uEFI keys because the the kernel and boot partition are not part of the stage 3. You are free to set up secure boot on your own as it is currently a not on our immediate to-do list.
