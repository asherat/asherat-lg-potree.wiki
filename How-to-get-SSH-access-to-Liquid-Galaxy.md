In order to enable the browser to send ssh commands by PHP, follow these steps:

Create ssh keys

    ssh-keygen (DON'T use a passphrase, as there is a known bug that it won't allow access)

Copy the ssh keys into an specific folder

    sudo mkdir /opt/www-files
    sudo cp $HOME/.ssh/id-rsa* /opt/www-files
    sudo chown www-data:www-data /opt/www-files
    sudo chown www-data:www-data /opt/www-files/*

Include the ssh keys into the LG master node authorized keys (it will prompt for the LG password)
    
    ssh-copy-id [username]@[LG_IP] (For example: "ssh-copy-id lg@10.100.0.101")

This will allow ssh connections using only the ssh keys instead of the password.