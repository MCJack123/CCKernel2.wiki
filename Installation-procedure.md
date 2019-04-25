Installation procedure:
* Create directory: /boot
* Create directory: /etc
* Create directory: /usr
* Create directory: /usr/lib
* Create directory: /usr/libexec
* Create directory: /usr/share
* Create directory: /usr/share/help
* Create directory: /var
* Create directory: /var/logs
* Copy: CCKernel2.lua -> /boot/
* Copy: bin -> /usr/
* Copy: init -> /etc/
* Copy: CCLog.lua -> /usr/lib/
* Copy: CCOSCrypto.lua -> /usr/lib/
* Copy: permissions/etc.permissions -> /etc/.permissions
* Copy: permissions/boot.permissions -> /boot/.permissions
* Copy: permissions/usr.permissions -> /usr/.permissions
* Copy: permissions/usr.lib.permissions -> /usr/lib/.permissions
* Copy: permissions/var.permissions -> /var/.permissions
* Copy: permissions/var.logs.permissions -> /var/logs/.permissions
* Append: /startup.lua -> [[shell.run("/boot/CCKernel2.lua")]]
Post-installation procedure:
* Create password file
* Reboot