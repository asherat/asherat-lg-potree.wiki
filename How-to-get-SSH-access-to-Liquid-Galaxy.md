In order to enable the browser to send ssh commands by PHP, follow these steps:
* apt-get install libssh2-php && service apache2 restart
* ssh-keygen (DON'T use a passphrase, as there is a known bug that it won't allow access)
* mkdir /opt/www-files
* cp $HOME/.ssh/id-rsa* /opt/www-files
* chown www-data:www-data /opt/www-files
* chown www-data:www-data /opt/www-files/*
* ssh-copy-id [username]@[LG_IP] (For example: "ssh-copy-id lg@10.100.0.101")

The last command will request the Liquid Galaxy to include our ssh keys inside authorized_keys. This will allow ssh connections using only the ssh keys instead of the password.