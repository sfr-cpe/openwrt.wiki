# TFTP server
You need a TFTP server to download the OpenWRT firmware from the bootloader. Later, when the OpenWRT firmware is flashed and running, you can upgrade from USB stick, web interface and more.  
On Linux, you can install *tftp-hpa* or *atftp* package. Some commands of the wiki must be adapted if the tftp server directory is not */tftpboot*.