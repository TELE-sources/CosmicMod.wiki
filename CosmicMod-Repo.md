In the next revision of CosmicMod it will not have the CosmicMod Gentoo Overlay added by default. You will need to add it via the commands below if you need a newer version of sof-firmware or pulseaudio. This is needed for newer Intel and Realtek audio drivers. You will know if you need to do this as you probably will have no sound. Run the block script below as su - or edit the script to suit your liking.

First edit your package.accept_keywords file and add the info below

media-sound/pulseaudio ~amd64

vim /etc/portage/package.accept_keywords

Then

layman -L &&

layman -a cosmicmod &&

layman -S &&

emerge --ask --verbose --sync &&

sleep 1m &&

emerge --ask --verbose --update --deep --newuse --with-bdeps=y @world

sleep 5m &&

emerge --ask --verbose --depclean &&

sleep 1m &&

eclean -d distfiles