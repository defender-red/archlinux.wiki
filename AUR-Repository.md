Quite a few additional programs available via `yaourt `if you enable the AUR repository which is user based so there are some gems and some old packages that just don't work.
### Package Manager
To add repository
`sudo nano /etc/pacman.conf`

    [archlinuxfr]
    SigLevel = Never
    Server = http://repo.archlinux.fr/$arch

`sudo pacman -Sy yaourt` Installs the package to work on AUR repository, works like `pacman`

Note the unsigned ones are easy to add, the signed ones need keys imported to work
List of repos https://wiki.archlinux.org/index.php/Unofficial_user_repositories#Unsigned_2