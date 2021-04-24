rc-update add ufw boot && 

sleep 9 && 

rc-service ufw start && 

sleep 9 && 

ufw default deny && 

sleep 9 && 

ufw enable 