emerge --ask --verbose --sync

emerge --ask --verbose --update --newuse --deep --with-bdeps=y @world

emerge --ask --verbose --depclean

eclean --deep distfiles

grub-mkconfig -o /boot/grub/grub.cfg