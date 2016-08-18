In order to enable the browser to send ssh commands by PHP, follow these steps:

Create ssh keys if you don't have them (DON'T use a passphrase, as there is a known bug that it won't allow access)

    ssh-keygen 

Copy the ssh keys into an specific folder

    sudo mkdir /opt/www-files
    sudo cp $HOME/.ssh/*id_rsa* /opt/www-files
    sudo chown www-data:www-data /opt/www-files
    sudo chown www-data:www-data /opt/www-files/*

**(IMPORTANT: The following steps must be repeated for every Liquid Galaxy that the server has to connect to)**  
Include the ssh keys into the desired LG master node authorized keys (it will prompt for the LG password)
    
    ssh-copy-id [username]@[LG_IP] (For example: "ssh-copy-id lg@10.100.0.101")

This will allow ssh connections using only the ssh keys instead of the password. Just try:

    ssh [username]@[LG_IP]